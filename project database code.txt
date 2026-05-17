CREATE DATABASE Hotel_Management;
USE Hotel_Management;


CREATE TABLE Customer (
    Customer_ID INT PRIMARY KEY,
    Full_Name VARCHAR(100),
    Phone VARCHAR(20),
    Email VARCHAR(100),
    Address VARCHAR(255)
);


CREATE TABLE Rooms (
    Room_ID INT PRIMARY KEY,
    Rooms_Num INT,
    Single VARCHAR(20),
    Double_Room VARCHAR(20),
    Suite VARCHAR(20),
    Price_Per_Night DECIMAL(10,2),
    Capacity INT,
    Available VARCHAR(20),
    Reserved VARCHAR(20),
    Maintenance VARCHAR(20)
);


CREATE TABLE Reservation (
    Reservation_ID INT PRIMARY KEY,
    Check_On_Date DATE,
    Check_Out_Date DATE,
    Reservation_On_Date DATE,
    Num_Of_Guests INT,
    Reservation_Status VARCHAR(50),
    Customer_ID INT,
    Room_ID INT,

    FOREIGN KEY (Customer_ID)
    REFERENCES Customer(Customer_ID),

    FOREIGN KEY (Room_ID)
    REFERENCES Rooms(Room_ID)
);


CREATE TABLE Payments (
    Payments_ID INT PRIMARY KEY,
    Payments_Date DATE,
    Amount DECIMAL(10,2),
    Payments_Method VARCHAR(50),
    Payments_Status VARCHAR(50),
    Reservation_ID INT,

    FOREIGN KEY (Reservation_ID)
    REFERENCES Reservation(Reservation_ID)
);


CREATE TABLE Services (
    Services_ID INT PRIMARY KEY,
    Services_Name VARCHAR(100),
    Services_Price DECIMAL(10,2),
    Description VARCHAR(255)
);


CREATE TABLE Staff (
    Staff_ID INT PRIMARY KEY,
    Full_Name VARCHAR(100),
    Role VARCHAR(50),
    Phone VARCHAR(20),
    Salary DECIMAL(10,2),
    Shift_Time VARCHAR(50)
);


INSERT INTO Customer
VALUES
(1, 'Ahmed Ali', '01012345678', 'ahmed@gmail.com', 'Cairo'),
(2, 'Sara Mohamed', '01198765432', 'sara@gmail.com', 'Alexandria'),
(3, 'Omar Hassan', '01255555555', 'omar@gmail.com', 'Giza');


INSERT INTO Rooms
VALUES
(101, 101, 'Yes', 'No', 'No', 1000.00, 1, 'Available', 'No', 'No'),
(102, 102, 'No', 'Yes', 'No', 1800.00, 2, 'Reserved', 'Yes', 'No'),
(103, 103, 'No', 'No', 'Yes', 3000.00, 4, 'Available', 'No', 'No');

INSERT INTO Reservation
VALUES
(1, '2026-05-20', '2026-05-25', '2026-05-15', 2, 'Confirmed', 1, 102),
(2, '2026-06-01', '2026-06-05', '2026-05-18', 1, 'Pending', 2, 101);


INSERT INTO Payments
VALUES
(1, '2026-05-15', 5000.00, 'Cash', 'Paid', 1),
(2, '2026-05-18', 2000.00, 'Visa', 'Pending', 2);


INSERT INTO Services
VALUES
(1, 'WiFi', 100.00, 'High Speed Internet'),
(2, 'Laundry', 200.00, 'Laundry Service'),
(3, 'Breakfast', 150.00, 'Daily Breakfast');


INSERT INTO Staff
VALUES
(1, 'Mohamed Adel', 'Manager', '01022223333', 12000.00, 'Morning'),
(2, 'Nour Ahmed', 'Receptionist', '01144445555', 7000.00, 'Night');


SELECT * FROM Customer;

SELECT * FROM Rooms;

SELECT * FROM Reservation;

SELECT * FROM Payments;


SELECT * FROM Rooms
WHERE Available = 'Available';

SELECT * FROM Reservation
WHERE Reservation_Status = 'Confirmed';


SELECT Customer.Full_Name,
       Rooms.Rooms_Num,
       Reservation.Check_On_Date,
       Reservation.Check_Out_Date
FROM Reservation
JOIN Customer
ON Reservation.Customer_ID = Customer.Customer_ID
JOIN Rooms
ON Reservation.Room_ID = Rooms.Room_ID;


SELECT COUNT(*) AS Total_Customers
FROM Customer;

SELECT SUM(Amount) AS Total_Payments
FROM Payments;

SELECT AVG(Price_Per_Night) AS Average_Room_Price
FROM Rooms;


UPDATE Rooms
SET Available = 'Reserved'
WHERE Room_ID = 101;

UPDATE Reservation
SET Reservation_Status = 'Confirmed'
WHERE Reservation_ID = 2;


DELETE FROM Payments
WHERE Payments_ID = 2;

DELETE FROM Reservation
WHERE Reservation_ID = 2;


CREATE VIEW Customer_Reservation_View AS

SELECT Customer.Full_Name,
       Rooms.Rooms_Num,
       Reservation.Check_On_Date,
       Reservation.Check_Out_Date,
       Reservation.Reservation_Status

FROM Reservation

JOIN Customer
ON Reservation.Customer_ID = Customer.Customer_ID

JOIN Rooms
ON Reservation.Room_ID = Rooms.Room_ID;


SELECT * FROM Customer_Reservation_View;


SELECT * FROM Rooms
ORDER BY Price_Per_Night DESC;


SELECT * FROM Customer
WHERE Full_Name LIKE 'A%';


SELECT * FROM Rooms
WHERE Price_Per_Night
BETWEEN 1000 AND 3000;

CREATE INDEX idx_customer_name
ON Customer(Full_Name);

SHOW TABLES;