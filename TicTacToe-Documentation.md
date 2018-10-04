# IntroToCppAssessment : TicTacToe Documentation

#  I.Requirements

## Description of Problem
- Name: **Tic Tac Toe**
  
- **Problem Statement:** Implement where two players can play tic tac toe
  
- **Problem Specification:**
    - The game must consist of two players in order to play
    - Each person have their own token
    - Only one person can win the game

- **Requirements**
    - A *2D array* is used for the board
    - int input is use for the players so they can input there token
    - During each turn each player must place down a token
    - When a players has three token place in a row the game is over

- **Input Information:**
    - N/A

- **Input Item:**
    - N/A

- **Ouput Information**
    - The program will ask for a player to enter a number 
    - Once a player has enter a number a token will appear on a 2D array grid
    - It will then ask for the next player to input a number to place a token

- **User Interface Information**
    - A player will input a number between 1-9 for the *2D array grid*
    - The number will then act as a token once the player has press a number
    - User will see **X**,**O** as a token once a number has been press
    - https://media.giphy.com/media/TITLmt0Ub5DVRduk0t/giphy.gif

# II. Design Documentation
  - **System Architecture Description**
    - |int Main()|
      |----------|

# III. Implementation Documentation
```c++
int main()
{
	char board[3][3] = { { ' ', ' ', ' ' },{ ' ', ' ', ' ' },{ ' ', ' ', ' ' } };
	char activeToken = 'x';
	int input;

	std::cout << "Welcome to TicTacToe, Please use number to place a piece, P1 - X's and P2 O's" << std::endl;
	system("pause");
	system("cls");


	while (true)
	{
		std::cin >> input;
		system("cls");
		if (input == 1 && board[0][0] != 'x' && board[0][0] != 'o')
		{
			board[0][0] = activeToken;
		}
		if (input == 2 && board[0][1] != 'x' && board[0][1] != 'o')
		{
			board[0][1] = activeToken;
		}
		if (input == 3 && board[0][2] != 'x' && board[0][2] != 'o')
		{
			board[0][2] = activeToken;
		}
		if (input == 4 && board[1][0] != 'x' && board[1][0] != 'o')
		{
			board[1][0] = activeToken;
		}
		if (input == 5 && board[1][1] != 'x' && board[1][1] != 'o')
		{
			board[1][1] = activeToken;
		}
		if (input == 6 && board[1][2] != 'x' && board[1][2] != 'o')
		{
			board[1][2] = activeToken;
		}
		if (input == 7 && board[2][0] != 'x' && board[2][0] != 'o')
		{
			board[2][0] = activeToken;
		}
		if (input == 8 && board[2][1] != 'x' && board[2][1] != 'o')
		{
			board[2][1] = activeToken;
		}
		if (input == 9 && board[2][2] != 'x' && board[2][2] != 'o')
		{
			board[2][2] = activeToken;

		}

		/*
		check if anything in input stream if so ignore ask for valid input
		*/
		while (std::cin.fail())
		{
			std::cout << "Invalid move\n";

		}

		std::cout << "Next Player Turn.\n";
		activeToken = (activeToken == 'x') ? 'o' : 'x';


		std::cout << "| " << board[0][0] << " | " << board[0][1] << " | " << board[0][2] << " |" << std::endl;
		std::cout << "|___|___|___|" << std::endl;
		std::cout << "| " << board[1][0] << " | " << board[1][1] << " | " << board[1][2] << " |" << std::endl;
		std::cout << "|___|___|___|" << std::endl;
		std::cout << "| " << board[2][0] << " | " << board[2][1] << " | " << board[2][2] << " |" << std::endl;
		std::cout << "|___|___|___|" << std::endl;

	}

	system("pause");
	return 0;
}