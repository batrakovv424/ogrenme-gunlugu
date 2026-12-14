# C++ Fonksiyonlar

## Nerede karşılaştım?
Bilgisayar Mühendisliği programlama dersinde yazdığım kodların tekrar eden kısımlarını düzenlerken ve modüler hale getirirken fonksiyonlar konusuyla karşılaştım.

## Ne öğrendim?
Fonksiyonların belirli bir görevi yerine getiren bağımsız kod blokları olduğunu, parametre alarak dışarıdan veri işleyebildiğini ve `return` anahtar kelimesiyle çağrıldığı yere sonuç döndürebildiğini öğrendim.

## Örnek
```cpp
#include <iostream>
using namespace std;

int topla(int a, int b) {
    return a + b;
}

int main() {
    cout << "Toplam: " << topla(4, 7) << endl;
    return 0;
}
#Kaynak
[cppreference - Functions](https://en.cppreference.com/w/cpp/language/functions)
