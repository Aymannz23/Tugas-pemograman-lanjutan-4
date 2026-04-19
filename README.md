* Header filenya

#ifndef POINT2D_HPP
#define POINT2D_HPP

class Point2D {
private:
    double x, y;

public:
    Point2D(double x = 0, double y = 0);

    double getX() const;
    double getY() const;

    double distanceTo(const Point2D& other) const;
};

#endif


*Triangle

#ifndef TRIANGLE_HPP
#define TRIANGLE_HPP

#include "point2d.hpp"
#include <string>

class Triangle {
private:
    Point2D A, B, C;

public:
    Triangle(Point2D A, Point2D B, Point2D C);

    double sideAB() const;
    double sideBC() const;
    double sideCA() const;

    std::string getType() const;
};

#endif


* Source file

#include "point2d.hpp"
#include <cmath>

Point2D::Point2D(double x, double y) : x(x), y(y) {}

double Point2D::getX() const {
    return x;
}

double Point2D::getY() const {
    return y;
}

double Point2D::distanceTo(const Point2D& other) const {
    return sqrt(pow(other.getX() - x, 2) + pow(other.getY() - y, 2));
}

* triangle

#include "triangle.hpp"
#include <cmath>
#include <algorithm>

Triangle::Triangle(Point2D A, Point2D B, Point2D C)
    : A(A), B(B), C(C) {}

double Triangle::sideAB() const {
    return A.distanceTo(B);
}

double Triangle::sideBC() const {
    return B.distanceTo(C);
}

double Triangle::sideCA() const {
    return C.distanceTo(A);
}

std::string Triangle::getType() const {
    double a = sideAB();
    double b = sideBC();
    double c = sideCA();

    const double EPS = 1e-6;

    // sama sisi
    if (fabs(a - b) < EPS && fabs(b - c) < EPS)
        return "sama sisi";

    // sama kaki
    if (fabs(a - b) < EPS || fabs(b - c) < EPS || fabs(a - c) < EPS)
        return "sama kaki";

    // siku-siku
    double s[3] = {a, b, c};
    std::sort(s, s + 3);

    if (fabs(pow(s[0], 2) + pow(s[1], 2) - pow(s[2], 2)) < EPS)
        return "siku-siku";

    // lainnya
    return "sembarang";
}


* main.cpp

#include <iostream>
#include "triangle.hpp"

using namespace std;

int main() {
    Point2D A(0, 0);
    Point2D B(3, 0);
    Point2D C(0, 4);

    Triangle t(A, B, C);

    cout << "Jenis segitiga: " << t.getType() << endl;

    return 0;
}

*compile vscode
g++ src/main.cpp src/point2d.cpp src/triangle.cpp -I include -o main

* Run
./main
