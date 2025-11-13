# ProjecT 

This is a program for converting text to sinusoid and printing it in terminal (or saveing in txt file).

<img width="1903" height="928" alt="image" src="https://github.com/user-attachments/assets/be3522e5-75d5-4a9b-beac-11d14e399b28" />


**Created:** 2023


## Project Resources

- [Github Repo](https://github.com/rezocrypt/)


# Getting Started

To get a local copy up and running follow these simple example steps.

## Prerequisites

You need to have the following things installed on your pc.

- Install `gcc`.
- Install `git`.

## Installation

Here are steps to download, build and install the following software.

1. Clone the repo
```sh 
git clone https://github.com/rezocrypt/terminal-modulator
```

2. Go to the directory
```sh
cd terminal-modulator 
```

3. Build the project.
```sh
make
```

4. Run the project
```sh
./resomodulator
```


# Usage

First of all write string you want to convert to sinusoid.

Also the result is saved in file sinusoid.txt


Configure:

If you wnat to edit parameters open resomodulator.c and edit few variables.

int width = 950; // Set width of your terminal
int height = 80; // Set height of every line
int amplitude_0 = 2; // Amplitude of signal 0
int amplitude_1 = 8; // Amplitude of signal 1
char matrix[80][100000]; // Also put height here and put width very big
char filename[] = "sinusoid.txt"; // Filename where will be saved sinusoid


# License

ProjecT codebase is licensed under GNU GPLv3 license. Please refer to the LICENSE.txt file for detailed information.


# Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement".
Don't forget to give the project a star! Thanks again!

1. Fork the Project
2. Create your Feature Branch
3. Commit your Changes
4. Push to the Branch
5. Open a Pull Request

## Top Contributors

- [Rezocrypt](https://github.com/rezocrypt) - Original author of the project. 


# Contact

- Me - [Telegram](https://t.me/rezocrypt) - rezocrypt@gmail.com
