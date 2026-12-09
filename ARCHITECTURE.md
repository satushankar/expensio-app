# Architecture

<!--
  TODO Krish: this file is the one a reviewing engineer will actually read.
  I have filled in only what the Play Store listing and your LinkedIn confirm.
  Everything marked TODO needs your answer, because inventing it would be worse
  than leaving it blank. Twenty minutes here is worth more than any README theme.
-->

## Constraints that shaped it

Expensio is offline first. The app has to work with no network, on a slow
connection, and with the internet permission denied. Cloud backup is opt in, so
the local store is the source of truth and sync is an extra, never a dependency.

## Stack

React Native, Expo, TypeScript.

## Local persistence

TODO: which store, and why. SQLite, MMKV, AsyncStorage, WatermelonDB, something
else? What does the schema look like for accounts, transactions and budgets?

## State management

TODO: Redux, Zustand, Context, React Query, or hooks only?

## Cloud backup

TODO: how does opt-in backup work? What is uploaded, in what format, how is a
restore reconciled against local data, and what happens on a conflict?

## Export pipeline

The app exports CSV, PDF, JSON and XLSX.

TODO: which libraries, and how is a large export kept off the UI thread?

## Security

Biometric and PIN lock are implemented.

TODO: where is the PIN stored, and is the local database encrypted at rest?

## Charts

Donut charts, category breakdowns and a daily flow view.

TODO: which charting library, and what did you do about performance on long
transaction lists?

## What I would change

TODO: the most useful section in this file. Name one decision you would make
differently and say why. Engineers reading a student's repo look for exactly
this, because it separates people who shipped something from people who
followed a tutorial.
