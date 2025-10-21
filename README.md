# Homework5

#define _CRT_SECURE_NO_DEPRECATE
#include <stdio.h>
#include <locale.h>
#include <math.h>
#define _USE_MATH_DEFINES


int main() {
	setlocale(LC_CTYPE, "RUS");
	double x, y, result;

	printf("Введите значение x = ");
	scanf("%lf", &x);
	printf("Введите значение y = ");
	scanf("%lf", &y);


	printf("F(%.lf,%.lf)= %lf", x, y, (x + (2.0 + y) / (x * x)) / (y + 1 / pow(x * x + 10.0, 1 / 2.f)));
	return 0;
}
