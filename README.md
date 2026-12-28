# Handwritten Digit Recognition implemented in pure SQL
![Header Image](https://github.com/lszel/SQL-Neural-Network/blob/main/img/header.jpg)

![100% SQL orange](https://img.shields.io/badge/100%25-SQL-orange)
![Dataset MNIST 4169E1](https://img.shields.io/badge/Dataset-MNIST-4169E1)
![AI Neural Network 8A2BE2](https://img.shields.io/badge/AI-Neural%20Network-8A2BE2)


Author: László Szél

Date: 2021-02-01

This is a simple neural network for handwritten digit recognition, and it is implemented in pure SQL. The image transformation from MNIST sample data to database records are implemented in SQL too.

The trainig and the test samples are downloadable mnist training and test files from here:
http://yann.lecun.com/exdb/mnist/

The files:
* http://yann.lecun.com/exdb/mnist/train-images-idx3-ubyte.gz:  training set images (9912422 bytes)
* http://yann.lecun.com/exdb/mnist/train-labels-idx1-ubyte.gz:  training set labels (28881 bytes)
* http://yann.lecun.com/exdb/mnist/t10k-images-idx3-ubyte.gz:   test set images (1648877 bytes)
* http://yann.lecun.com/exdb/mnist/t10k-labels-idx1-ubyte.gz:   test set labels (4542 bytes) 

Extract them to a folder, for example to /home/centos/mnist or you can copy them into the data directory of the mariadb directly.


## Check before run
You can check some enviroment settings with the sql script

## Import data and create tables
This sql file loads the original mnist files into a table and split them to separate rows for faster use.

## Extra functions
![Show_image_function](https://github.com/lszel/SQL-Neural-Network/blob/main/img/show_image.jpg)

## Main tables
If the sample data is visible for the mariadb, than you can create the databas

## Activation and derivative functions
* RectifiedLinearUnit
* Sigmoid
* Hiperbolictangent
* And the derivatives :)

## Computational views
These views are contains the base calculations for learning and backpropagation. 

## Learning and test procedures
Main procedures and functions for learning and testing. 

## create network
With the next sql you can set the size of layers, and it creates the neurons and the weigths.


If the network is ready, you can initiate the learning with a command:

call train(number of cycles, the batch size, learning rate);

for example:
call train(20,100,0.01);


# SQL Neural Network

A lightweight, pure SQL implementation of a neural network built from scratch. This project demonstrates how complex machine learning algorithms and mathematical computations can be executed directly within a relational database management system (RDBMS) without relying on external programming languages like Python or R.

## 🚀 Overview

While databases are traditionally used strictly for data storage and CRUD operations, this repository proves that SQL is powerful enough to handle the matrix multiplications and backpropagation required for training neural networks. 

By utilizing stored procedures, views, and optimized query logic, this project bridges the gap between relational databases and artificial intelligence.

## 🧠 Key Features

- **Pure SQL Architecture:** No external AI libraries, Python scripts, or data pipelines. Everything runs directly inside the database engine.
- **Matrix Operations in SQL:** Implementation of forward propagation and backpropagation using set-based SQL queries.
- **Activation Functions:** Built-in SQL functions for activation layers (e.g., Sigmoid, ReLU).
- **Dataset Agnostic:** Designed to be easily adaptable for various classification or regression tasks directly on your existing database tables.

## 🛠️ Tech Stack & Prerequisites

- **Database Engine:** T-SQL / PL-SQL / MySQL/MariaDB (Adaptable to most major SQL dialects)
- **Concepts Used:** Stored Procedures, Dynamic SQL, Recursive CTEs, Database Index Tuning for performance.

## 📈 Use Cases

- **In-Database Analytics:** Training and scoring models exactly where the data lives, eliminating ETL overhead.
- **Legacy System Integration:** Bringing AI capabilities to traditional enterprise environments (such as banking or ERP systems) without altering the core infrastructure.
- **Educational Value:** A deep-dive exploration into the mathematical mechanics of neural networks from a database administrator/developer perspective.

## 🧑‍💻 Author

**László Szél**  
Software Developer specializing in Delphi, SQL, and critical enterprise/banking systems.
- LinkedIn: [https://linkedin.com](https://linkedin.com)

