#ifndef SHIP_H
#define SHIP_H

class Ship
{
private:
    double x, y;

public:
    Ship();
    Ship(int startX, int startY);
    ~Ship();

    void setXPos(double newX);
    double getXPos();
    void setYPos(double newY);
    double getYPos();

    void moveShip(char direction);
    void moveShip(char direction1, char direction2);


};
#endif // SHIP_H
