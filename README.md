# Project MVP - Agriculture Tracking

An application that can add and retrieve crop data to a csv and based on that data, display the remaining crop lifespan and the current stage its in.

## The Problem

As a person who likes to plant tomatoes back at home, I want to build an application to track the lifecycle of my crops. When it comes to gardening the most important thing is staying on top of crop lifecycles and understanding when to harvest the fruits of the crops and how much time it has left. 

## How It Works

To solve the issue of managing the lifecycle and harvest dates of crops I built a react application that stores the current lifecycles of a person's crops. From that storage the app can then use the current date to decide when crops need to be harvested and what stage in the lifecycle they are in. The person can update the current entries of crops by adding a new entry, and if they want to save it they click the save button which downloads a csv for them to use as replacement for the csv in the project. 
![System_Diagram-2.pdf](https://github.com/user-attachments/files/35579449/System_Diagram-2.pdf)



## Tech Stack

- **Language:** React, Typescript, HTML.
- **Storage:** CSV
- **Libraries:** PapaParse, date-fns, npm 

## Setup

```bash
git clone https://github.com/Penguin4tonight/CS193Project.git
cd CS193Project
cd React-Agriculture
npm install
npm install papaparse
npm install date-fns
```

## Usage
Starting from the root directory of the project
```
cd React-Agriculture
npm run dev
```

On the GUI before you do anything you should click Grab Data to grab the data in the csv.
Once you have done that you can enter data into the 8 boxes for a new crop entry.
The boxes in order are 
1. Crop_type: the name of the crop. Ex: "Tomato"
2. Start_date: the date you planted the crop. (YYYY/MM/DD) Ex: "2026/11/20"
3. Life_span_here: a number on how many days the crop is expected to live from seed to death. Ex: "100"
4. Germination_span: a number on how many days it takes to reach Germination stage. Ex: "10"
5. Vegetative_Growth: a number on how many days it takes to reach Vegetative Growth stage. Ex: "20"
6. Reproductive_Growh: a number on how many days it takes to reach Reproductive Growth stage. Ex: "40"
7. Fruit_Development: a number on how many days it takes to reach Fruit Development Stage. Ex: "60"
8. Maturity: a number on how many days it takes to reach maturity. Ex: "80"
(All boxes that require a number should be the number of days since the start_date. For instance in the example tomato, the maturity is 80 days starting from 2026/11/20)

Pressing Add Data, adds the entry to the current data which should be displayed on screen.
In order to save the data click the Save Data button, which will download a csv to your laptop. 
Take that csv, rename it to "Crop.csv", and place it into the public folder where it will ask if you want to replace the current csv.
Click yes that you want to replace, once you have done that the next time you do npm run dev to run the application again you can click Grab Data and your updated data should be displayed. 

## Roadmap

- [X] Colors to demonstrate lifecycle of Crops.
- [ ] Small Crop images to help individual when it comes to looking at site.
- [ ] Ability to display crop lifecycles from most urgent to least urgent.

## Demo
https://youtu.be/EijiZr0AkPs

## Author

Richard John, https://github.com/Penguin4tonight. 

