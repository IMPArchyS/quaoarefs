---
icon: material/code-braces
hide:
    - footer
---

# :material-code-braces: Basics { .lgreen }

## Data types

```cpp
#include <iostream>
using namespace std;
int main() {
    /// g++ 11.2.0 - Windows | Linux
    cout << sizeof(char) << endl;      // 1 bytes | 1 bytes
    cout << sizeof(int) << endl;       // 4 bytes | 4 bytes
    cout << sizeof(float) << endl;     // 4 bytes | 4 bytes
    cout << sizeof(double) << endl;    // 8 bytes | 8 bytes
    cout << sizeof(long) << endl;      // 4 bytes | 8 bytes
    cout << sizeof(long long) << endl; // 8 bytes | 8 bytes
    return 0;
}
```

## Ternary operators

```cpp
#include <iostream>
using namespace std;
int main() {
    int lvl = 1,speed = 1;

    if(lvl>=5) speed=5;
    else speed=3;
    // speed = (if)lvl>=5 then(?) true : false
    speed = lvl >= 5 ? 5 : 3;
    return 0;
}
```

## Pass by pointer / value + overload functions

```cpp
#include <iostream>
using namespace std;

// pass by pointer
int addOne(int *a) {
    cout << "using pass by pointer -> ";
    return (*a)++;
}

// pass by value
int addOne(int a) {
    cout << "using pass by value -> ";
    return ++a;
}

int main() {
    int x = 10;
    int* ptr = &x;
    cout << ptr << "\n"; // address (x)
    cout << *ptr << "\n"; // value (* <- dereference )

    addOne(ptr); // <-- overload func use pass by pointer
    cout << *ptr << "\n";
    *ptr = 10; // reset
    x = addOne(*ptr); // overload func use pass by value
    cout << x << "\n";
    return 0;
}
```

## Pass by reference / all about references

```cpp
#include <iostream>
using namespace std;

int more(int& x) {
    return ++x;
}

int more(int&& x) {
    return ++x;
}

int main() {
    int a = 10;
    int& b = a; // ref to (a), refs must point to valid memory, invalid -> int& b;
    int&& c = 10; // reference to const value;

    cout << "a: " << a << endl;
    cout << "b: " << b << endl;
    more(b); // func pass by reference (if input is variable)
    cout << a << "\n";
    cout << more(10) << "\n"; // func pass by reference (if input is constant)
}
```

## `<iomanip>`

```cpp
#include <iostream>
#include <iomanip>
using namespace std;
int main() {
    int a=2;

    /// SETBASE (a.k.a print in hex,dec,oct)
    cout << setbase(10);
    cout << "DEC(10): " << 90 << "\n";
    cout << setbase(16);
    cout << "HEX(16): " << 90 << "\n";
    cout << setbase(8);
    cout << "OCT(8): " << 90 << "\n";
    cout << setbase(a); // (a) = any different as 16,8,10 -> will be DEC
    cout << "ZERO: " << 90 << "\n";

    /// SETW (a.k.a how many spaces before value)
    cout << setw(10); // 10 spaces before value
    cout << 72 << "\n";

    /// SETFILL (a.k.a if i dont want spaces but something else)
    cout << setfill('-') << setw(10); // needs to be set what
    cout << 72 << "\n";

    /// setprecision (a.k.a alt for printf(%.Xf) floating val precision)
    double val = 3.18303;
    cout << setprecision(3) << val << "\n"; // 3 digits after punc
    cout << setprecision(0) << val << "\n"; // 0 digits
    cout << setprecision(10) << val << "\n"; // 10 digits
    cout << setprecision(4) << fixed << val << "\n"; // fixed -> after 4th will be 0's
    cout << setprecision(7) << val << "\n";
    return 0;
}
```

## Lambdas

```cpp
#include <iostream>
#include <vector>
#include <functional>
using namespace std;
int main() {
    vector<int> values = {1, 2, 3, 4, 5};
    auto it = find_if(values.begin(), values.end(),[](int v) { return v > 3;}); // [] captures nothing
    cout << *it << endl;

    int a = 10;
    auto lambda = [=](int val) { cout << val << endl;}; // [=] by value , [&] by reference
    lambda(a);

    return 0;
}
```

## Overloading

```cpp
#include <iostream>
#include <string>
class City {
public:
    // Constructor
    City(size_t pop = 0,size_t factories = 0, std::string name = "null", std::string faction = "null")
    : population(pop), factories(factories), name(name), faction(faction) {}
    // overloaded operator+ // always return the class type
    City operator+(const City& other) {
        population += other.population;
        factories += other.factories;
        name += " & " + other.name;
        faction += " & " + other.faction;
        return *this;
    }
		// overloaded operator<< needs to be a friend function if you use private members
    friend std::ostream& operator<<(std::ostream& os, const City& city);
private:
    size_t population;
    size_t factories;
    std::string name;
    std::string faction;
};
// overloaded for std::cout
std::ostream& operator<<(std::ostream& os, const City& city) {
    os << "Population: " << city.population << " factories: " << city.factories << "\n";
    os << "Cities: " << city.name << " factions: " << city.faction << "\n";
    return os;
}

int main() {
    City n1(200000,30,"Hamburg","German");
    City n2(304241,64,"Paris","French");
    std::cout << n1+n2;
    return 0;
}
```

## Templates

```cpp
#include <iostream>
/// T je any type, which means it will be the type we pass in
template<typename T>
T max(T a, T b) {return a > b ? a : b;}

int main() {
    std::cout << max(3,4) << "\n";
    std::cout << max(3.12f,3.54f) << "\n";
    std::cout << max("befds","basd") << "\n";
    std::cout << max('h','a') << "\n";
    return 0;
}
```

## Strings

```cpp
#include <iostream>
#include <string>
using namespace std;
// copying strings is heavy, use pass by reference
void printString(const string& str) {
    cout << str << endl;
}
int main() {
    // right side is of type const char*, which gets implicitly converted
    string name = "Entity";
    // sadly we cant do something like string school = "STU" + "FEI"
    string school = (string)"STU "+"FEI "; // this is how it works
    school += "BA "; // alternative to the above code

    bool constains = school.find("STU") != string::npos; // does it containts this substring?

    cout << school.size() << "\n"; // returns size (in our case string length)
    cout << school.length() << "\n"; // returns length (in our case string length)

    printString(school);
    school.resize(school.size()+2,'2'); // changes string size and fills with that char

    printString(school);
    school.resize(8); // changes size of string

    printString(school);
    school.clear(); // clears whole string
    cout << ":" << school << "\n";

    if(school.empty() == true) // bool operation if string is empty
    cout << "empty string\n";

    // useful functions from the string library
    string str = "This is a long quite usefull string!";
    cout << str.find("use") << "\n"; // returns index of first char of the looked up string
    string subStr1 = str.substr(10,4); // starting index, string length
    printString(subStr1);

    name = "Juicy Berry";
    school = "Sweet Berry";

    if(name.compare(school) != false) // reliable string comparison
    cout << name << "isnt a: " << school << "\n";

    if(name.compare(6,5,"Berry") == false) // comparison of substring with string
    cout << "still " << name << " is a " << "Berry\n";

    if(school.compare(school.size()-5,5,"Berry") == false) // comparison of substring with string
    cout << "and " << school << " is also a " << "Berry\n";

    if(name.compare(6,5,school,6,5) == false) // comparison of 2 substrings
    cout << "In conclusion, both are berries.\n";
    return 0;
}
```

## Casting

```cpp
#include <iostream>
using namespace std;
class Base {
public:
    Base() {}
    virtual ~Base() {}
};

class Derived : public Base {
public:
    Derived() {}
    ~Derived() {}
};

class Another : public Base {
public:
    Another() {}
    ~Another() {}
};

int main() {
    // C-style casting
    float val = 5.25f;
    float a  = (int)val + 5.2f;

    // C++ style casting (preffered)
    float b = static_cast<int>(val) + 5.3;
    cout << a << "\n";
    cout << b << "\n";

    // C++ checking at runtime if Another has same base class
    Derived* derived = new Derived();
    Base* base = derived;
    Another* another = dynamic_cast<Another*>(base);

    if(another == nullptr)
    cout << "base isnt instance of another\n";

    delete derived;

    // casting of const values to mutable values
    int notCon = 3;
    const int& refCon = notCon;
    const_cast<int&>(refCon) = 4;
    cout << notCon << "\n";

    // type punning for embedded programming
    double d = 5.3;
    double g = reinterpret_cast<float&>(d);
    return 0;
}
```
