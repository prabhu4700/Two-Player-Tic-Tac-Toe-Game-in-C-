# Two-Player-Tic-Tac-Toe-Game-in-C-
This simple C++ console game lets two players take turns marking X and O on a 3x3 board. It checks rows, columns, and diagonals for a win, detects draws when the board is full, and prints the final result clearly. Easy to run and paste straight into a GitHub file for your task submission.



#include <iostream>
#include <vector>

void printBoard(const std::vector<std::vector<char>>& board) {
    std::cout << "\n";
    for (int r = 0; r < 3; ++r) {
        std::cout << " " << board[r][0] << " | " << board[r][1] << " | " << board[r][2] << "\n";
        if (r < 2) {
            std::cout << "---+---+---\n";
        }
    }
    std::cout << "\n";
}

bool checkWin(const std::vector<std::vector<char>>& board, char player) {
    for (int i = 0; i < 3; ++i) {
        if ((board[i][0] == player && board[i][1] == player && board[i][2] == player) ||
            (board[0][i] == player && board[1][i] == player && board[2][i] == player)) {
            return true;
        }
    }
    return (board[0][0] == player && board[1][1] == player && board[2][2] == player) ||
           (board[0][2] == player && board[1][1] == player && board[2][0] == player);
}

bool isBoardFull(const std::vector<std::vector<char>>& board) {
    for (const auto& row : board) {
        for (char cell : row) {
            if (cell == ' ') {
                return false;
            }
        }
    }
    return true;
}

int main() {
    std::vector<std::vector<char>> board(3, std::vector<char>(3, ' '));
    char currentPlayer = 'X';

    std::cout << "Tic-Tac-Toe (Row and Column numbers are 1 to 3)\n";

    while (true) {
        printBoard(board);
        int row, col;
        std::cout << "Player " << currentPlayer << ", enter row (1-3) and column (1-3): ";
        if (!(std::cin >> row >> col)) {
            std::cin.clear();
            std::cin.ignore(10000, '\n');
            std::cout << "Invalid input. Please enter two numbers from 1 to 3.\n";
            continue;
        }

        if (row < 1 || row > 3 || col < 1 || col > 3) {
            std::cout << "Position out of range. Choose 1 to 3.\n";
            continue;
        }

        if (board[row - 1][col - 1] != ' ') {
            std::cout << "Spot already taken. Try another cell.\n";
            continue;
        }

        board[row - 1][col - 1] = currentPlayer;

        if (checkWin(board, currentPlayer)) {
            printBoard(board);
            std::cout << "Player " << currentPlayer << " wins!\n";
            break;
        }

        if (isBoardFull(board)) {
            printBoard(board);
            std::cout << "Game is a draw!\n";
            break;
        }

        currentPlayer = (currentPlayer == 'X') ? 'O' : 'X';
    }

    return 0;
}
