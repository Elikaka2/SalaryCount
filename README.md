# Salary Calculator (Blazor)

This is a simple web application built with **Blazor** that calculates a user's salary after tax. The interface allows users to adjust salary, work rate, and tax percentage using sliders or text inputs.

## Features

* Adjust **base salary** using a slider or input field.
* Set **work rate** (for example 0.5, 1, 1.5, etc.).
* Change **tax percentage (NDFL)**.
* Automatically calculates **final salary after tax**.
* Displays a **color indicator** depending on the salary level.
* Shows a short **description of income level** compared to typical salaries in Russia.

## Formula

The salary is calculated using the following formula:

`Pay = Salary × Rate × (1 − Tax / 100)`

## Interface

The page includes:

* Salary slider (5,000 – 300,000 ₽)
* Rate slider (0.1 – 5)
* Tax slider (1% – 100%)
* Result block with calculated salary and description.

## Additional Information

The interface also includes informational notes about:

* **Minimum wage in Russia (2026)**.
* **Progressive income tax rates** introduced in 2026.

## Technologies

* **Blazor**
* **C#**
* **HTML / CSS**

This project demonstrates basic **data binding, calculations, and UI interaction in Blazor**.