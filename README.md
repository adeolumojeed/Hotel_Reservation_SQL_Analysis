# Hotel_Reservation_SQL_Analysis
Hotel Reservation SQL Analysis is a SQL Server project that analyzes hotel booking data to answer business questions about reservations, room types, pricing, customer behavior, and market segments. It demonstrates SQL skills including filtering, joins, aggregation, grouping, and data analysis.

CREATE DATABASE Hotel;
USE Hotel,
SELECT * FROM Hotel;

1.--What is the total number of reservations in the dataset?

SELECT COUNT(*) AS Total_Reservations
FROM Hotel;

2--Which meal plan is the most popular among guests?
SELECT 
    type_of_meal_plan,
    COUNT(*) AS Total_Reservations
FROM Hotel
GROUP BY type_of_meal_plan
ORDER BY Total_Reservations DESC;

3--What is the average price per room for reservations involving children?

SELECT AVG(avg_price_per_room) AS Average_Price_Per_Room
FROM Hotel
WHERE no_of_children > 0;

4-- How many reservations were made for the year 20XX (replace XX with the desired year)?
SELECT COUNT(*) AS Total_Reservations
FROM Hotel
WHERE YEAR(arrival_date) = 2024;

5--What is the most commonly booked room type?
SELECT TOP 1
    room_type_reserved,
    COUNT(*) AS Total_Bookings
FROM Hotel
GROUP BY room_type_reserved
ORDER BY Total_Bookings DESC;

6--How many reservations fall on a weekend (no_of_weekend_nights > 0)?
SELECT COUNT(*) AS Weekend_Reservations
FROM Hotel
WHERE no_of_weekend_nights > 0;

7--. What is the highest and lowest lead time for reservations?
SELECT
    MAX(lead_time) AS Highest_Lead_Time,
    MIN(lead_time) AS Lowest_Lead_Time
FROM Hotel;

8-- What is the most common market segment type for reservations?
SELECT TOP 1
    market_segment_type,
    COUNT(*) AS Total_Reservations
FROM Hotel
GROUP BY market_segment_type
ORDER BY Total_Reservations DESC;

9--How many reservations have a booking status of "Confirmed"?
SELECT COUNT(*) AS Confirmed_Reservations
FROM Hotel
WHERE booking_status = 'Confirmed';

10--. What is the total number of adults and children across all reservations?

SELECT
    SUM(no_of_adults) AS Total_Adults,
    SUM(no_of_children) AS Total_Children
FROM Hotel;

11--What is the average number of weekend nights for reservations involving children?

SELECT 
    AVG(no_of_weekend_nights) AS Average_Weekend_Nights
FROM Hotel
WHERE no_of_children > 0;

12-- . How many reservations were made in each month of the year?

SELECT
    DATENAME(MONTH, arrival_date) AS Month_Name,
    COUNT(*) AS Total_Reservations
FROM Hotel
GROUP BY DATENAME(MONTH, arrival_date),
         MONTH(arrival_date)
ORDER BY MONTH(arrival_date);

13--What is the average number of nights (both weekend and weekday) spent by guests for each room 
type?
SELECT
    room_type_reserved,
    AVG(no_of_weekend_nights + no_of_week_nights) AS Average_Total_Nights
FROM Hotel
GROUP BY room_type_reserved
ORDER BY room_type_reserved;


14--For reservations involving children, what is the most common room type, and what is the average 
price for that room type?

SELECT TOP 1
    room_type_reserved,
    COUNT(*) AS Total_Reservations,
    AVG(avg_price_per_room) AS Average_Price
FROM Hotel
WHERE no_of_children > 0
GROUP BY room_type_reserved
ORDER BY Total_Reservations DESC;

15--Find the market segment type that generates the highest average price per room.
SELECT TOP 1
    market_segment_type,
    AVG(avg_price_per_room) AS Average_Price_Per_Room
FROM Hotel
GROUP BY market_segment_type
ORDER BY Average_Price_Per_Room DESC;



