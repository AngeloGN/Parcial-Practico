#include <iostream>
#include <string>
using namespace std;

const int Max_Conductores = 10;
const int Max_Viajes = 10;


float ValidarDatos(string Mensaje) {
	float Valor;


	do {
		cout << Mensaje;
		cin >> Valor;
		if (Valor < 0) {
			cout << "Error: No se permite Valores Negativos. \n";
		}
	} while (Valor < 0);
	return Valor;
}

float CalcularTotal(int NumViajes, float Distancias[], float Costos[]) {
	float Total = 0;
	for (int i = 0; i < NumViajes; i++) {
		Total += Distancias[i] * Costos[i];
	}
	return Total;
}



float PromedioDistancia(float TotalDistancia, int TotalViajes) {
	if (TotalViajes == 0) return 0;
	return TotalDistancia / TotalViajes;
}

int main()
{
	int CantidadConductores;
	string Nombres[Max_Conductores];
	float Totales[Max_Conductores];
	float Distancias, Costos;
	float TotalDistancias = 0;
	int TotalViajesGlobal = 0;

	do {
		cout << "Ingrese la Cantidad de Conductores (Maximo 10): ";
		cin >> CantidadConductores;
		if (CantidadConductores < 1 || CantidadConductores > Max_Conductores) {
			cout << "Cantidad Invalida. Intente Otra vez. \n";
		}
	} while (CantidadConductores < 1 || CantidadConductores > Max_Conductores);

		float MayorTotal = 0;
		string ConductorMayor;


		for (int i = 0; i < CantidadConductores; i++) {
			cout << "\n Ingrese el Nombre del Conductor #" << (i + 1) << ": ";
			cin.ignore();
			getline(cin, Nombres[i]);

			int NumViajes;

			do {
				cout << "Ingrese Numeros de Viajes Realizados por " << Nombres[i] << " (max. 10): ";
				cin >> NumViajes;
				if (NumViajes < 1 || NumViajes > Max_Viajes) {
					cout << "Número inválido. Intente nuevamente.\n";
				}
			} while (NumViajes < 1 || NumViajes > Max_Viajes);

			float Distancias[Max_Viajes], costos[Max_Viajes];

			for (int j = 0; j < NumViajes; j++) {
				cout << "\nViaje #" << (j + 1) << ":\n";
				Distancias[j] = ValidarDatos(" - Distancia (km): ");
				costos[j] = ValidarDatos(" - Costo por km: ");
				TotalDistancias += Distancias[j];
			}

			float totalGanado = CalcularTotal(NumViajes, Distancias, costos);
			Totales[i] = totalGanado;
			TotalViajesGlobal += NumViajes;

			if (totalGanado > MayorTotal) {
				MayorTotal = totalGanado;
				ConductorMayor = Nombres[i];
			}
		}
			

		cout << "\nResumen de conductores:\n";
		cout << "----------------------------\n";
		cout << "Nombre\t\tTotal ganado\n";
		for (int i = 0; i < CantidadConductores; i++) {
			cout << Nombres[i] << "\t\t$" << Totales[i] << "\n";
		}

		cout << "\nPromedio de distancia por viaje: " << PromedioDistancia(TotalDistancias, TotalViajesGlobal) << " km\n";
		cout << "Conductor con mayor ingreso: " << ConductorMayor << " ($" << MayorTotal << ")\n";

		return 0;
}


		

		

	
	






