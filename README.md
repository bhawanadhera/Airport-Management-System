# Airport-Management-System
SQL-based Airport Management System to manage flights, passengers, staff, and ticket bookings efficiently.
Database Schema

1.1 Airports Table
CREATE TABLE Airports (
 airport_id INT PRIMARY KEY,
 name VARCHAR(100),
 location VARCHAR(100),
 code VARCHAR(10)
);

INSERT INTO Airports (airport_id, name, location, code) 
VALUES 
(1, 'Los Angeles International Airport', 'Los Angeles, CA', 'LAX'),
(2, 'John F. Kennedy International Airport', 'New York, NY', 'JFK'),
(3, 'Heathrow Airport', 'London, UK', 'LHR'),
(4, 'Dubai International Airport', 'Dubai, UAE', 'DXB'),
(5, 'Tokyo Haneda Airport', 'Tokyo, Japan', 'HND');

1.2 Airlines Table
CREATE TABLE Airlines (
 airline_id INT PRIMARY KEY,
 name VARCHAR(100),
 country VARCHAR(100)
);

INSERT INTO Airlines (airline_id, name, country) 
VALUES 
(1, 'Delta Airlines', 'USA'),
(2, 'British Airways', 'UK'),
(3, 'Qantas', 'Australia'),
(4, 'Emirates', 'UAE'),
(5, 'Japan Airlines', 'Japan');
	
1.3 Flight Table

CREATE TABLE Flights (
 flight_id INT PRIMARY KEY,
 airline_id INT,
 departure_airport_id INT,
 arrival_airport_id INT,
 departure_time DATETIME,
 arrival_time DATETIME,
 FOREIGN KEY (airline_id) REFERENCES Airlines(airline_id),
 FOREIGN KEY (departure_airport_id) REFERENCES Airports(airport_id),
 FOREIGN KEY (arrival_airport_id) REFERENCES Airports(airport_id)
);

INSERT INTO Flights (flight_id, airline_id, departure_airport_id, arrival_airport_id, departure_time, arrival_time) 
VALUES 
(1, 1, 1, 2, '2021-06-15 08:00:00', '2021-06-15 16:00:00'),
(2, 2, 2, 3, '2021-06-16 09:00:00', '2021-06-16 21:00:00'),
(3, 3, 3, 1, '2021-06-17 10:00:00', '2021-06-17 18:00:00'),
(4, 4, 4, 5, '2021-06-18 11:00:00', '2021-06-18 19:00:00'),
(5, 5, 5, 4, '2021-06-19 12:00:00', '2021-06-19 20:00:00');

1.4 Passengers Table

CREATE TABLE Passengers (
 passenger_id INT PRIMARY KEY,
 name VARCHAR(100),
 passport_number VARCHAR(20),
 nationality VARCHAR(50),
 gender VARCHAR(10)
);

INSERT INTO Passengers (passenger_id, name, passport_number, nationality, gender) 
VALUES 
(1, 'bIsma', 'A12345678', 'India', 'Female'),
(2, 'Ahsan', 'B23456789', 'Pakistan', 'Male'),
(3, 'Ahmed', 'C34567890', 'Australia', 'Male'),
(4, 'Ali', 'D45678901', 'UAE', 'Male'),
(5, 'Sana', 'E56789012', 'Japan', 'Female');




1.5 Employees Table

CREATE TABLE Employees (
 employee_id INT PRIMARY KEY,
 name VARCHAR(100),
 position VARCHAR(50),
 airport_id INT,
 gender VARCHAR(10),
 FOREIGN KEY (airport_id) REFERENCES Airports(airport_id)
);

INSERT INTO Employees (employee_id, name, position, airport_id, gender) 
VALUES 
(1, 'Alia', 'Manager', 1, 'Female'),
(2, 'Mohit', 'Security', 2, 'Male'),
(3, 'Imran', 'Ground Staff', 3, 'Male'),
(4, 'Ahmed', 'Customs', 4, 'Male'),
(5, 'Satoshi', 'Maintenance', 5, 'Male');

1.6 Terminals Table

CREATE TABLE Terminals (
 terminal_id INT PRIMARY KEY,
 airport_id INT,
 terminal_name VARCHAR(100),
 FOREIGN KEY (airport_id) REFERENCES Airports(airport_id)
);

INSERT INTO Terminals (terminal_id, airport_id, terminal_name) 
VALUES 
(1, 1, 'Terminal 1'),
(2, 2, 'Terminal 2'),
(3, 3, 'Terminal 3'),
(4, 4, 'Terminal 4'),
(5, 5, 'Terminal 5');

1.7 Gates Table

CREATE TABLE Gates (
 gate_id INT PRIMARY KEY,
 terminal_id INT,
 gate_number VARCHAR(10),
 FOREIGN KEY (terminal_id) REFERENCES Terminals(terminal_id)
);

INSERT INTO Gates (gate_id, terminal_id, gate_number) 
VALUES 
(1, 1, 'A1'),
(2, 2, 'B2'),
(3, 3, 'C3'),
(4, 4, 'D4'),
(5, 5, 'E5');


1.8 Airlines Table

CREATE TABLE Tickets (
 ticket_id INT PRIMARY KEY,
 flight_id INT,
 passenger_id INT,
 seat_number VARCHAR(10),
 price DECIMAL(10, 2),
 FOREIGN KEY (flight_id) REFERENCES Flights(flight_id),
 FOREIGN KEY (passenger_id) REFERENCES Passengers(passenger_id)
);

INSERT INTO Tickets (ticket_id, flight_id, passenger_id, seat_number, price) 
VALUES 
(1, 1, 1, '12A', 300.00),
(2, 2, 2, '15B', 450.00),
(3, 3, 3, '22C', 500.00),
(4, 4, 4, '18A', 400.00),
(5, 5, 5, '24B', 550.00);
1.9 Luggage Table

CREATE TABLE Luggage (
 luggage_id INT PRIMARY KEY,
 ticket_id INT,
 weight DECIMAL(5, 2),
 type VARCHAR(50),
 FOREIGN KEY (ticket_id) REFERENCES Tickets(ticket_id)
);

INSERT INTO Luggage (luggage_id, ticket_id, weight, type) 
VALUES 
(1, 1, 23.5, 'Checked'),
(2, 2, 15.0, 'Cabin'),
(3, 3, 20.0, 'Checked'),
(4, 4, 25.0, 'Checked'),
(5, 5, 18.0, 'Cabin');

Normalization




Step 3: Third Norm Form(3NF) 




3. Entity Relationships
Airports: Manages information about airports.
Airlines: Manages information about airlines.
Flights: Manages flight details and references to airlines, departure, and arrival airports.
Passengers: Manages passenger details.
Employees: Manages employee details and their associated airport.
Terminals: Manages terminal details within airports.
Gates: Manages gate details within terminals.
Tickets: Manages ticket details and references to flights and passengers.
Luggage: Manages luggage details and references to tickets.


4. SQL Queries
-- Retrieve passengers with their corresponding flight information
SELECT p.name AS passenger_name, f.flight_id, f.departure_airport_id, f.arrival_airport_id
FROM Passengers p
INNER JOIN Tickets t ON p.passenger_id = t.passenger_id
INNER JOIN Flights f ON t.flight_id = f.flight_id;


-- Retrieve employees with their corresponding airport information
SELECT e.name AS employee_name, e.position, a.name AS airport_name
FROM Employees e
INNER JOIN Airports a ON e.airport_id = a.airport_id;




-- Retrieve flights with their corresponding airline information
SELECT f.flight_id, f.departure_time, f.arrival_time, a.name AS airline_name
FROM Flights f
INNER JOIN Airlines a ON f.airline_id = a.airline_id;


-- Retrieve passengers from a specific country
SELECT *
FROM Passengers
WHERE nationality = 'Pakistan';


-- Retrieve flights departing from a specific airport
SELECT *
FROM Flights
WHERE departure_airport_id = 1; -- Assuming 1 is the ID for Los Angeles International Airport


-- Retrieve employees who are male and work in security
SELECT *
FROM Employees
WHERE gender = 'Male' AND position = 'Security';


-- Retrieve passengers with their luggage information
SELECT p.name AS passenger_name, l.weight, l.type
FROM Passengers p
INNER JOIN Tickets t ON p.passenger_id = t.passenger_id
INNER JOIN Luggage l ON t.ticket_id = l.ticket_id;

-- Retrieve flights arriving at a specific airport
SELECT *
FROM Flights
WHERE arrival_airport_id = 3; -- Assuming 3 is the ID for Heathrow Airport

-- Retrieve passengers who are females and have checked luggage
SELECT p.name AS passenger_name, l.weight, l.type
FROM Passengers p
INNER JOIN Tickets t ON p.passenger_id = t.passenger_id
INNER JOIN Luggage l ON t.ticket_id = l.ticket_id
WHERE p.gender = 'Female' AND l.type = 'Checked';

-- Retrieve employees who work in maintenance and their airport information
SELECT e.name AS employee_name, e.position, a.name AS airport_name
FROM Employees e
INNER JOIN Airports a ON e.airport_id = a.airport_id
WHERE e.position = 'Maintenance';

--Aggrigate Functions
SELECT a.name AS airline_name, COUNT(f.flight_id) AS total_flights
FROM Airlines a
INNER JOIN Flights f ON a.airline_id = f.airline_id
GROUP BY a.name;

Aggrigate Functions
SELECT f.flight_id, SUM(l.weight) AS total_luggage_weight
FROM Flights f
INNER JOIN Tickets t ON f.flight_id = t.flight_id
INNER JOIN Luggage l ON t.ticket_id = l.ticket_id
GROUP BY f.flight_id;


	

