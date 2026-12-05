-- Часть 3

CREATE TABLE project_budget_stats (
    stats_id INT AUTO_INCREMENT PRIMARY KEY,
    calculation_date DATE NOT NULL,
    avg_budget DECIMAL(18,2),
    sum_budget DECIMAL(18,2),
    max_budget DECIMAL(18,2),
    min_budget DECIMAL(18,2)
);

CREATE PROCEDURE save_project_budget_stats()
INSERT INTO project_budget_stats (
    calculation_date,
    avg_budget,
    sum_budget,
    max_budget,
    min_budget
)
SELECT
    CURRENT_DATE(),
    AVG(budget),
    SUM(budget),
    MAX(budget),
    MIN(budget)
FROM projects;

CALL save_project_budget_stats();

SELECT *
FROM project_budget_stats;

-- процедура save_project_budget_stats. Она рассчитывает среднее значение, сумму, максимум и минимум бюджетов проектов. Результаты записываются в таблицу project_budget_stats с текущей датой

CREATE PROCEDURE get_client_projects(IN p_client_id INT)
SELECT project_id, project_name, start_date,
       planned_end_date, budget
FROM projects
WHERE client_id = p_client_id
ORDER BY start_date;

CALL get_client_projects(1);

-- процедура get_client_projects для просмотра проектов клиента. Номер клиента передаётся во входном параметре p_client_id. Результат сортируется по дате начала проекта

DELIMITER //

CREATE FUNCTION count_employee_tasks(p_employee_id INT)
RETURNS INT
READS SQL DATA
BEGIN
    DECLARE total INT;

    SELECT COUNT(*) INTO total
    FROM tasks
    WHERE employee_id = p_employee_id;

    RETURN total;
END//

DELIMITER ;

-- Функция подсчитывает количество задач выбранного сотрудника. Результат записывается в локальную переменную total.

SELECT count_employee_tasks(1) AS task_count;

DELIMITER //

CREATE FUNCTION count_client_projects(p_client_id INT)
RETURNS INT
READS SQL DATA
BEGIN
    DECLARE total INT;

    SELECT COUNT(*) INTO total
    FROM projects
    WHERE client_id = p_client_id;

    RETURN total;
END//

DELIMITER ;

SELECT count_client_projects(1) AS project_count;

-- Создадим функцию count_client_projects. Она подсчитывает количество проектов клиента. Результат сохраняется в локальную переменную total.

-- Добавим столбец service_count для хранения количества услуг каждого проекта. В дальнейшем его значение будут автоматически обновлять триггеры

ALTER TABLE projects
ADD COLUMN service_count INT NOT NULL DEFAULT 0;

UPDATE projects
SET service_count = (
    SELECT COUNT(*)
    FROM project_services
    WHERE project_services.project_id = projects.project_id
);

SELECT project_id, project_name, service_count
FROM projects
ORDER BY project_id;

-- триггер after_project_service_insert. После добавления записи в project_services он автоматически увеличивает количество услуг соответствующего проекта на единицу

CREATE TRIGGER after_project_service_insert
AFTER INSERT ON project_services
FOR EACH ROW
UPDATE projects
SET service_count = service_count + 1
WHERE project_id = NEW.project_id;

-- Проверим триггер добавления

INSERT INTO project_services (project_id, service_id)
VALUES (1, 5);

SELECT project_id, project_name, service_count
FROM projects
WHERE project_id = 1;

-- триггер after_project_service_delete. После удаления записи из project_services он автоматически уменьшается

CREATE TRIGGER after_project_service_delete
AFTER DELETE ON project_services
FOR EACH ROW
UPDATE projects
SET service_count = service_count - 1
WHERE project_id = OLD.project_id;

-- Удалим добавленную связь проекта с услугой. Проверим уменьшение счётчика.

DELETE FROM project_services
WHERE project_id = 1 AND service_id = 5;

SELECT project_id, project_name, service_count
FROM projects
WHERE project_id = 1;

-- процедура резервного копирования таблицы project_services. Каждая пара записывается в таблицу project_services_backup

CREATE TABLE project_services_backup LIKE project_services;

DELIMITER //

CREATE PROCEDURE backup_project_services()
BEGIN
    DECLARE done INT DEFAULT 0;
    DECLARE v_project INT;
    DECLARE v_service INT;

    DECLARE cur CURSOR FOR
        SELECT project_id, service_id
        FROM project_services;

    DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = 1;

    DELETE FROM project_services_backup;

    OPEN cur;

    copy_loop: LOOP
        FETCH cur INTO v_project, v_service;

        IF done = 1 THEN
            LEAVE copy_loop;
        END IF;

        INSERT INTO project_services_backup
            (project_id, service_id)
        VALUES (v_project, v_service);
    END LOOP;

    CLOSE cur;
END//

DELIMITER ;

CALL backup_project_services();

SELECT *
FROM project_services_backup;

-- процедура recount_project_services. Для каждого проекта рассчитывается количество услуг и записывается в столбец service_count

DELIMITER //

CREATE PROCEDURE recount_project_services()
BEGIN
    DECLARE done INT DEFAULT 0;
    DECLARE v_project INT;
    DECLARE total INT;

    DECLARE cur CURSOR FOR
        SELECT project_id
        FROM projects;

    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET done = 1;

    OPEN cur;

    project_loop: LOOP
        FETCH cur INTO v_project;

        IF done = 1 THEN
            LEAVE project_loop;
        END IF;

        SELECT COUNT(*) INTO total
        FROM project_services
        WHERE project_id = v_project;

        UPDATE projects
        SET service_count = total
        WHERE project_id = v_project;
    END LOOP;

    CLOSE cur;
END//

DELIMITER ;

CALL recount_project_services();

SELECT project_id, project_name, service_count
FROM projects
ORDER BY project_id;

-- Часть 4.Дотасет создала сама и выгрузила

CREATE TABLE projects_import (
    row_id INT AUTO_INCREMENT PRIMARY KEY,
    project_name VARCHAR(200),
    client_name VARCHAR(200),
    service_name VARCHAR(100),
    budget_text VARCHAR(50),
    start_date_text VARCHAR(30),
    status_name VARCHAR(50)
);

-- поиск пропущенных значений в названиях клиентов, бюджетах, датах начала и статусах. Проверим NULL и пустые строки

SELECT *
FROM projects_import
WHERE ISNULL(client_name) OR client_name = ''
   OR ISNULL(budget_text) OR budget_text = ''
   OR ISNULL(start_date_text) OR start_date_text = ''
   OR ISNULL(status_name) OR status_name = '';

-- Для отображения пропущенного названия клиента используем COALESCE. NULL заменяется текстом Не указан

SELECT row_id, project_name,
       COALESCE(NULLIF(client_name, ''), 'Не указан') AS client_name
FROM projects_import
ORDER BY row_id;

-- Выполним поиск записей, у которых совпадают все исходные поля.  сгруппируем строки и оставим группы с количеством записей больше одной

SELECT project_name, client_name, service_name,
       budget_text, start_date_text, status_name,
       COUNT(*) AS repeat_count
FROM projects_import
GROUP BY project_name, client_name, service_name,
         budget_text, start_date_text, status_name
HAVING COUNT(*) > 1;

-- Выполним унификацию названий услуг.

UPDATE projects_import
SET service_name = 'SMM-сопровождение'
WHERE LOWER(service_name) IN ('smm', 'smm-сопровождение');

UPDATE projects_import
SET service_name = 'Дизайн'
WHERE LOWER(service_name) = 'дизайн';

UPDATE projects_import
SET service_name = 'Копирайтинг'
WHERE LOWER(service_name) = 'копирайтинг';

UPDATE projects_import
SET service_name = 'Видеосъёмка'
WHERE LOWER(service_name) IN ('видео', 'видеосъёмка');

-- Добавим столбцы budget и start_date. Удалим пробелы в бюджетах и заменим десятичную запятую точкой. Преобразуем бюджеты в числа, даты в формат DATE.

ALTER TABLE projects_import
ADD COLUMN budget DECIMAL(12,2),
ADD COLUMN start_date DATE;

UPDATE projects_import
SET budget = CONVERT(
        NULLIF(
            REPLACE(REPLACE(budget_text, ' ', ''), ',', '.'),
            ''
        ),
        DECIMAL(12,2)
    ),
    start_date = STR_TO_DATE(
        NULLIF(start_date_text, ''),
        '%d.%m.%Y'
    );

SELECT row_id, project_name,
       budget_text, budget,
       start_date_text, start_date
FROM projects_import
ORDER BY row_id;

-- поиск необычно высоких бюджетов

SELECT row_id, project_name, budget
FROM projects_import
WHERE budget > 1000000;

-- Рассчитаем количество заполненных бюджетов, среднее значение, стандартное отклонение, минимум и максимум.

SELECT
    COUNT(budget) AS budget_count,
    ROUND(AVG(budget), 2) AS avg_budget,
    ROUND(STDDEV_POP(budget), 2) AS std_budget,
    MIN(budget) AS min_budget,
    MAX(budget) AS max_budget
FROM projects_import;

-- Выполним ранжирование проектов по убыванию бюджета. Исп оконную функцию DENSE_RANK

SELECT project_name, budget,
       DENSE_RANK() OVER (ORDER BY budget DESC) AS budget_rank
FROM projects_import
WHERE budget IS NOT NULL
ORDER BY budget DESC;
