#include "ship.h"
#include <iostream>
#include "SDL_Plotter.h"

using namespace std;

const int START_X = 50;
const int START_Y = 50;

Ship::Ship()
{
    x = START_X;
    y = START_Y;
}

Ship::Ship(int startX, int startY)
{
    x = startX;
    y = startY;
}

Ship::~Ship()
{
    cout << "proof destructor called" << endl;
}

void Ship::setXPos(double newX)
{
    x = newX;
}

double Ship::getXPos()
{
    return x;
}

void Ship::moveShip(char direction)
{
    switch(direction)
    {
    case UP_ARROW:
        y++;
        break;
    case DOWN_ARROW:
        y--;
        break;
    case RIGHT_ARROW:
        x++;
        break;
    case LEFT_ARROW:
        x--;
        break;
    }
}

void Ship::moveShip(char direction1, char direction2)
{
    if(direction1 == UP_ARROW)
    {
        moveShip(UP_ARROW);
    }
    else if(direction1 == DOWN_ARROW)
    {
        moveShip(DOWN_ARROW);
    }
    else if(direction2 == RIGHT_ARROW)
    {
        moveShip(RIGHT_ARROW);
    }
    else if(direction2 == LEFT_ARROW)
    {
        moveShip(LEFT_ARROW);
    }
}
