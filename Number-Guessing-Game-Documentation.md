# IntroToCppAssessment: NumberGuessingGame Documentation

# I. Requirements
- **Description of Problem**
    - **Name:** Number Guessing Game 
  
    - **Problem Statment:**
        - Implement to where the computer have to guess the number the player thinking

    - **Problem Specification:**
        - The game can consist of *one* of *two* players
        - Once the computer has guess the correct number the game will be over

    - **Requirements:**
        - The game uses rand(); so it can implement random numbers
        - While Loop is implement so the computer can keep guessing
        - srand(time(NULL)); is also implement so rand(); would work
  
    - **Input Information:**
        - N/A

    - **Input Items:**
        - N/A

    - **Output Information:**
        - The program will ask if your number greater or less than
        - It would then print out the number which you are thinking of
        - If the number is not right it would keep guessing a random number

    - **User Interface Information:**
        - The player enter <,>,= into the program
        - If it right the player would enter a  = to end the game
        - https://media.giphy.com/media/47xwZk8L1unJ13o1mC/giphy.gif

# II. Design Documentation
- **System Architecture Description:**
    - |int Main()|
      |----------|
  
# III. Implementation Documentation
```c++
#include <cstdlib>
#include <ctime>
#include <iostream>

int main()
{
	srand(time(NULL));
	int guess;
	char input = 0;
	guess = rand() % 101;
	std::cout << "Think of a number\n";
	
	std::cout << " < If it less than" << std::endl;
	std::cout << " > If it greater than" << std::endl;
	std::cout << "= If it equal to" << std::endl;
	
	std::cout << "I will guess a random number..." << guess << std::endl;
	std::cin >> input;

	while(input != '=')
	{
		if (input == '<')
		{
			guess = rand() % guess;
			std::cout << "Is it Less than..." << guess << std::endl;
			std::cin >> input;
		}
		else if (input == '>')
		{
			guess = rand() % 101;
			std::cout << "Is it greater than..." << guess << std::endl;
			std::cin >> input;
		}
		else if (input == '=')
		{
			guess = rand() % 101;
			std::cout << "Is it equal to..." << guess << std::endl;
			std::cin >> input;
			break;
		}
		else
		{
			std::cout << "You guess correctly" << std::endl;
		}
	}

	system("pause");
}
```