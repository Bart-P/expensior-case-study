# Expensior Case Study

Expensior is an internal expense and workflow management tool built with Laravel, Vue, Inertia and SQLite.

The application was created to replace spreadsheet-based tracking of open expenses, recurring payments and loan-related workflows with a small, structured internal tool.

## Status

Productive internal tool.  
Expensior is used in daily business operations by a small internal user base.

The source code is private because the project contains company-specific business logic and internal workflow structures.

## Tech Stack

- Laravel
- Vue.js
- Inertia.js
- SQLite
- Tailwind CSS
- relational data models
- internal workflow logic

## Problem

The original process relied on manual tracking and spreadsheet-style workflows for expenses, recurring payments and loan-related payments.

This created typical operational problems:

- scattered information
- manual status tracking
- recurring payments managed by hand
- limited visibility into open and upcoming payments
- no structured workflow around loan-related expenses

Expensior was built to create a simple, consistent and low-cost internal system for these workflows.

## Core Features

- expense management
- recurring payment handling
- loan-related payment workflows
- manual creation of additional payments
- status tracking for operational payment workflows
- filtering and search for expenses
- structured data instead of spreadsheets
- SQLite-backed deployment for a small internal user base

## Screenshots

### Dashboard

![Dashboard](screenshots/expensior_dashboard_02.png)

### Recurring expenses overview

![Recurring expenses overview](screenshots/expensior_expenses.png)

### Loan workflow

![Loan workflow](screenshots/expensior_loan_edit.png)

## Architecture Overview

Expensior uses Laravel as the backend and Vue/Inertia for the frontend.

Laravel handles routing, validation, persistence, relationships and business logic. Vue/Inertia is used for the application interface, forms, tables, filters and interactive workflows.

The application was built pragmatically for a small internal user base. The focus was on solving the operational problem with a simple maintainable structure, rather than building a large accounting system.

## My Role

I designed and developed the application as a solo project.

My work includes:

- application structure and data modelling
- Laravel backend implementation
- Vue/Inertia frontend implementation
- expense and payment workflow logic
- recurring payment handling
- loan-related workflow modelling
- filtering and table functionality
- deployment for internal use

## What This Project Shows

- building practical internal tools with Laravel, Vue and Inertia
- translating operational finance workflows into software
- modelling recurring and loan-related business logic
- replacing spreadsheet-based tracking with structured data
- building low-cost software for small internal teams
- focusing on usefulness, simplicity and day-to-day reliability

## Notes

This repository is a public case study only.  
The production source code remains private.
