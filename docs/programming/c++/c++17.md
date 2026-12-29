---
icon: material/puzzle-plus-outline
hide:
    - footer
---

# :material-puzzle-plus-outline: C++17 { .lgreen }

## Returning multiple variables

```cpp
#include <iostream>
#include <string>
#include <tuple>

// alternative for tuple is pair which supports only 2 variables
// tuples can have up to X variables
std::tuple<std::string,int> createPlanet() {
    return {"Quaoar",51};
}

int main() {
    {   // first alternative
        auto planet = createPlanet();
        std::string& name = std::get<0>(planet);
        int age = std::get<1>(planet);
    }

    {   // second alternative
        std::string name;
        int age;
        std::tie(name, age) = createPlanet();
    }

    {   // C++17 alternative (best)
        auto[name, age] = createPlanet();
    }
    return 0;
}
```

## <optional>

```cpp
#include <iostream>
#include <fstream>
#include <optional>

// if there is no data retuurn an optional data type to check for errors
std::optional<std::string> readFile(const std::string& filename) {
    std::ifstream file(filename);
    if(file)
    {
        std::string result;
        file.close();
        return result;
    }
    return {};
}
int main() {
    std::optional<std::string> data = readFile("data.txt");

    std::string value = data.value_or("not present");

    if(data.has_value())
    std::cout << "success!\n";
    else
    std::cout << "failed to open!\n";

    return 0;
}
```

## <variant>

```cpp
#include <iostream>
#include <string>
#include <variant>

int main() {
    std::variant<std::string,int> val;
    val = "Cherry";
    // standard method to get value from variant
    std::cout << std::get<std::string>(val) << "\n";

    val = 7;
    // type safe variant, if it isnt that type returns nullptr
    if(auto ptr = std::get_if<std::string>(&val))
    {
        std::string& v = *ptr;
        std::cout << v << "\n";
    }
    else
    std::cout << "isnt a string\n";
    // alternative is val.index which returns the index of the type so string = 0, int = 1
    return 0;
}
```

## <any>

```cpp
#include <iostream>
#include <any>
 // variant is more type safe than any
int main() {
    // any variable type, more type safe than unions
    // for smaller data types works under the hood like std::variant, for bigger as a void ptr with heap alloc
    std::any data;
    data = 2;
    data = (std::string)"Cherry";
    // if it isnt of this type throw "bad throw any"
    std::string& strCherry = std::any_cast<std::string&>(data);

    return 0;
}
```

## string_view

```cpp
#include <iostream>
#include <string>

void printString(std::string_view str) {
    std::cout << str << std::endl;
}

void printString(const std::string& str) {
    std::cout << str << std::endl;
}

// compiler MSVC heap allocs for strings
// mingW, clang, g++ compilers alloc only for strings bigger than 32 bytes
// string_view is mainly for optimisations with strings
int main() {
    std::string name = "Cherry Blue";
    // for const strings use C style const char*
    const char* cName = "Cherry Gray";

    std::string firstName = name.substr(0,6);
    std::string SecondName = name.substr(7,4);

    // c++17 alternative using a under the hood pointer not copy
    std::string_view first(name.c_str(), 6);
    std::string_view second(name.c_str() + 7, 4);

    std::string_view firstC(cName, 6);
    std::string_view secondC(cName + 7, 4);

    printString(SecondName);
    printString(first);
    return 0;
}
```
