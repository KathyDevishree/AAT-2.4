-- Create Customer Table
CREATE TABLE Customer (
    customer_id INT PRIMARY KEY IDENTITY(1,1),
    first_name  VARCHAR(50),
    last_name   VARCHAR(50),
    email       VARCHAR(100),
    address     VARCHAR(150),
    city        VARCHAR(50),
    state       VARCHAR(50),
    zip         VARCHAR(10)
);

-- Insert Records into Customer
INSERT INTO Customer (first_name, last_name, email, address, city, state, zip) 
VALUES
('Kiran','Rao','kiran.rao@gmail.com','22 Park Street','Pune','MH','411001'),
('Meena','Iyer','meena.iyer@yahoo.com','18 Green Park','Delhi','DL','110016'),
('Arjun','Verma','arjun.verma@gmail.com','77 MG Road','Indore','MP','452001'),
('Swathi','Menon','swathi.menon@gmail.com','34 Lake View','Kochi','KL','682020'),
('Vikram','Joshi','vikram.joshi@outlook.com','90 Hill Top','Jaipur','RJ','302004');

-- Create Orders Table
CREATE TABLE Orders (
    order_id INT PRIMARY KEY,
    order_date DATE,
    amount DECIMAL(10,2),
    customer_id INT FOREIGN KEY REFERENCES Customer(customer_id)
);

-- Insert Records into Orders
INSERT INTO Orders (order_id, order_date, amount, customer_id) VALUES
(301, '2024-05-01', 1100.00, 1),
(302, '2024-05-15', 700.00, 2),
(303, '2024-06-10', 1450.00, 3),
(304, '2024-07-20', 980.00, 4),
(305, '2024-08-05', 2100.00, 5);

-- Queries
-- 1. Select only first_name and last_name
SELECT first_name, last_name FROM Customer;

-- 2. Records where first_name starts with 'S' and city = 'Kochi'
SELECT * FROM Customer
WHERE first_name LIKE 'S%' AND city = 'Kochi';

-- 3. Records where email has 'gmail'
SELECT * FROM Customer
WHERE email LIKE '%gmail.com';

-- 4. Records where last_name doesn't end with 'A'
SELECT * FROM Customer
WHERE last_name NOT LIKE '%A';

-- Joins
-- Inner Join
SELECT * FROM Customer c
INNER JOIN Orders o ON c.customer_id = o.customer_id;

-- Left Join
SELECT * FROM Customer c
LEFT JOIN Orders o ON c.customer_id = o.customer_id;

-- Right Join
SELECT * FROM Customer c
RIGHT JOIN Orders o ON c.customer_id = o.customer_id;

-- Full Outer Join
SELECT * FROM Customer c
FULL OUTER JOIN Orders o ON c.customer_id = o.customer_id;

-- Update Statement
UPDATE Orders
SET amount = 100.00
WHERE customer_id = 3;
