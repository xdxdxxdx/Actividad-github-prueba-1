# Actividad-github (C++)

```cpp
#include <iostream>
#include <string>

using namespace std;

int main() {

    // Declaración de variables
    int n1 = 0, n2 = 0;
    int rs = 0, rr = 0, rm = 0, rd = 0;

    // Solicitar datos
    cout << "Primer numero: ";
    cin >> n1;

    cout << "Segundo numero: ";
    cin >> n2;

    // Operaciones
    rs = n1 + n2;
    rr = n1 - n2;
    rm = n1 * n2;

    if(n2 != 0) {
        rd = n1 / n2;
    }

    // Resultados
    cout << "Resultado de la suma: " << rs << endl;
    cout << "Resultado de la resta: " << rr << endl;
    cout << "Resultado de la multiplicacion: " << rm << endl;

    if(n2 != 0) {
        cout << "Resultado de la division: " << rd << endl;
    } else {
        cout << "No se puede dividir entre 0" << endl;
    }

    return 0;
}
```


