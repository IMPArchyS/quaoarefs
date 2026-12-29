---
icon: material/shape-outline
hide:
    - footer
---

# :material-shape-outline: OOP { .lgreen }

## Class / Struct

```cpp
#include <iostream>
using namespace std;
// struct has everything public by default
struct Entity {
    int x,y;

    void print() {
        cout << "x: " << x << " y: " << y << endl;
    }
};
// class has everything private by default
class Player {
    int x,y;

public: // from this point everything is public, variables should be private
    void passValue(int X, int Y) {
        x = X; y = Y;
    }
    void print() {
        cout << "pX: " << x << " pY: " << y << endl;
    }
};

int main() {
    Entity e = {1,1};
    // x,y are public so we can access their values and change them
    e.x = 10;
    e.y = 10;
    e.print();
    // structs should be only used for simple data containers
    Player p;
    // we cannot access x,y for Player, because they are private
    p.passValue(15,15);
    p.print();
    return 0;
}
```

## Constructors

```cpp
#include <iostream>
class Entity {
    // class atributes (variables)
    int x,y;
public: // public from this line
    // default constructor
    Entity()
    {
        x = 10;
        y = 10;
    }
    // parametric constructor
    Entity(int X,int Y)
    {
        x = X;
        y = Y;
    }
    // method of a class
    void print() {
        std::cout << x << "," << y << std::endl;
    }
};

int main() {
    Entity e; // default constructor is called
    e.print();
    Entity e1(15,15); // parametric constructor is called
    e1.print();
    return 0;
}
```

## Destructors

```cpp
#include <iostream>
using namespace std;
// destructor aj constructor work the same with heap allocs
class Entity {
public: // constructor aj destructor have to be public
    // called everytime a object is created
    Entity() {
        cout << "Entity created!" << endl;
    }
    // called everytime a object is destroyed
    ~Entity() {
        cout << "Entity destroyed!" << endl;
    }
    void move() {
        cout << "Entity is moving\n";
    }
};

void fizzle() {
    Entity e; // object e gets created
    e.move();
} // Entity e gets destroyed here

int main() {
    fizzle();
    return 0;
}
```

## Inheritance

```cpp
#include <iostream>
using namespace std;

class Entity {
public:
    int x,y;
    // default constructor
    Entity() {
        x = 0;
        y = 0;
    }
    // param constructor
    Entity(int X,int Y) {
        x = X;
        y = Y;
    }
    // example method
    void move(int mX,int mY) {
        x += mX;
        y += mY;
        cout << "moving to: " << x << "," << y << endl;
    }
};
// Player needs the same atributes as Entity, we use Inheritance
// Player is a sub-class of Entity
// Inheritance Player is also an Entity type which means -> Entity | Player
class Player : public Entity {
    const char* name = "Player";
public:
    // constructors aren't inherited
    Player() {
        x = 0;
        y = 0;
    }
    void printName() {
        cout << name << endl;
    }
};

int main() {
    // everything what is in Entity, the Player object has access to it
    Player p;
    p.move(5,5);
    p.printName();
    cout << sizeof(Entity) << endl; // 2 int = 8 bytes
    cout << sizeof(Player) << endl; // 2 int + 1 char pointer => 8+8=16 on Windows
    return 0;
}
```

## Member Initializer Lists

```cpp
#include <iostream>
using namespace std;

class Entity {
protected:
    int x;
public:
    // shortened format, memberVariable(InputVariable) sets to that value
    Entity(int X) x(X) {}
};

class Player : public Entity {
    Entity e;
public:
    // as base class only has a param constructor, we need to call it here
    Player(int x) : e(4), Entity(x) {}
};

int main() {
    Player player;
    return 0;
}
```

## Virtual Destructors

```cpp
#include <iostream>
using namespace std;

class Entity {
public:
    Entity() {
        cout << "Constructing Entity\n";
    }
    // ensures its called when we call inherited class via base class pointers
    virtual ~Entity() {
        cout << "Destroying Entity\n";
    }
};

class Player : public Entity {
public:
    Player() {
        cout << "Constructing Player\n";
    }
    ~Player() {
        cout << "Destroying Player\n";
    }
};
// if we inherit, always declare the base destructor as virtual for memory safety
int main() {
    Entity *e = new Entity;
    delete e;

    cout << ":::::::::::::\n";

    Player* p = new Player;
    delete p;

    cout << ":::::::::::::\n";
    // no virtual destructor = memory leak here
    Entity* pol = new Player;
    delete pol;
    return 0;
}
```

## Move semantics with std::move

```cpp
#include <iostream>
#include <cstring>

class String {
public:
    String() = default;
    String(const char* s) {
        std::cout << "Created\n";
        length = strlen(s)+1;
        data = new char[length];
        memcpy(data, s, length);
    }
    // copy creates temp object for passing the data from o to new
    String(const String& o) {
        std::cout << "Copied\n";
        length = o.length;
        data = new char[length];
        memcpy(data, o.data, length);
    }
    // move constructors always need to be noexpect to be callable
    // move treats o as L-value, which doesnt alloc memory
    String(String&& o) noexcept {
        std::cout << "Moved\n";
        length = o.length;
        data = o.data;

        o.length = 0;
        o.data = nullptr;
    }

    void print() {
        std::cout << data << "\n";
    }

    ~String(){ std::cout << "Destroyed\n"; delete[] data; }
private:
    char* data;
    size_t length;
};

class Entity {
public:
    Entity(const String& name) : name(name) {}
    // we call std::move to cast a R-value to a L-value
    // here we need std::move otherwise we call the copy constructor
    Entity(String&& name) noexcept : name(std::move(name)) {}

    void printName() {
        name.print();
    }
private:
    String name;
};

int main() {
    Entity entity("Stuba");
    entity.printName();
    return 0;
}
```

## <vector>

```cpp
#include <iostream>
#include <vector>

void printVector(const std::vector<int>& v) {
    for(auto i : v)
        std::cout << i << " ";
    std::cout << std::endl;
}
int main() {
    std::vector<int> v = {0,1,2,3,4,5,6,7};
    printVector(v);
    v.resize(4);
    printVector(v);
    v.emplace_back(4);
    printVector(v);
    v.erase(v.begin()+2);
    printVector(v);
    v.clear();
    if(!v.empty())
    printVector(v);
    else std::cout << "Empty vector!" << std::endl;
    return 0;
}
```

## maps

```cpp
#include <iostream>
#include <map>
#include <unordered_map>

enum class locationType {
    SWAMP,FIELDS,MOUNTAINS,BARRENS
};

struct Building {
    std::string cityName;
    size_t floors;
    size_t rooms;
    size_t capacity;
    bool empty;
};

struct Point {
    locationType locationType;
    std::string location;
    int x, y;

    // overload for comparrison operator
    bool operator<(const Point& other) const
    {
        return x < other.x;
    }
};
// if we want custom hash keys for custom data types
// we need to add our own hash function, so the compiler knows what to do
// if we also want custom data types, we need to overload the hash function
// with this code we can now use e.g. std::map<Point,int> pointsForPointCapture;
namespace std {
    template<>
    struct hash<Point> {
        size_t operator()(const Point& key) {
            return hash<locationType>()(key.locationType);
        }
    };
};
int main() {
    // UNORDERED_MAP is faster than MAP
    // map is an ordered binary tree
    // map is an unordered binary tree
    // firstly we add to the map a "key" which is in principle the index, then data

    // key is of type string and map has data types Building
    std::unordered_map<std::string,Building> buildingsInfo;
    buildingsInfo["Bratislava"] = Building{"Bratislava",1,4,5,true};
    buildingsInfo["Nitra"] = Building{"Nitra",3,8,7,false};
    buildingsInfo["Kosice"] = Building{"Kosice",1,2,2,true};
    buildingsInfo["Trnava"] = Building{"Trnava",2,6,3,false};



    // key is type locationType and map has data types Point
    // sorts based on how they are written inside the enum class
    // so "first" element is SWAMP, next FIELDS, MOUNTAINS, BARRENS
    std::map<locationType,Point> points;
    points[locationType::SWAMP] = Point{locationType::SWAMP,"Swamps of Sigma",3,6};
    points[locationType::BARRENS] = Point{locationType::BARRENS,"Wastelands",12,0};
    points[locationType::FIELDS] = Point{locationType::FIELDS,"Fields of Justice",64,35};
    points[locationType::MOUNTAINS] = Point{locationType::MOUNTAINS,"Rocky Mountains",-69,72};

    // for const data we need to use .at() this doesnt also add it to the map
    // .find() != .end() checks if it exists
    if(points.find(locationType::SWAMP) != points.end())
        const Point& swampPoint = points.at(locationType::SWAMP);

    for(const auto& [locationType,location] : points) {
        std::cout << location.location << " at -> x: " << location.x << " , y: " << location.y << " | ";
        switch (locationType) {
        case locationType::BARRENS:
            std::cout << "Located in biome : Barrens\n";
            break;
        case locationType::SWAMP:
            std::cout << "Located in biome : Swamps\n";
            break;
        case locationType::MOUNTAINS:
            std::cout << "Located in biome : Mountains\n";
            break;
        case locationType::FIELDS:
            std::cout << "Located in biome : Fields\n";
            break;
        }
    }

    std::map<Point,int> pointsForCapture;
    pointsForCapture[Point{locationType::SWAMP,"Swamps of Sigma",3,6}] = 204;
    return 0;
}
```

## Iterators

```cpp
#include <iostream>
#include <vector>
#include <unordered_map>

int main() {
    std::vector<int> points = {1,2,3,4,5};

    // range based for loop
    for(auto i : points)
        std::cout << i << "\n";

    // in STL some data containers cant be indexed, so we use iterators
    // iterators are just pointers to the next element
    std::unordered_map<std::string,int> map;
    map["STUBA"] = 5;
    map["C++"] = 2;

    for(auto it = map.begin(); it != map.end(); it++) {
        auto& key = it->first;
        auto& val = it->second;

        std::cout << key << "=" << val << "\n";
    }
    // alternative prefered (element for loop)
    for(auto x : map) {
        auto& key = x.first;
        auto& val = x.second;

        std::cout << key << "=" << val << "\n";
    }
    // alternative 2 for pairs
    for(auto [key,val] : map)
        std::cout << key << "=" << val << "\n";

    return 0;
}
```

## Unions

```cpp
#include <iostream>
using namespace std;

struct Vector2 {
    float x,y;
};

struct Vector4 {
    // union of 2 anonym structs vector2 a -> x,y vector2 b -> z,t
    union {
        struct {
            float x,y,z,t;
        };
        struct {
            Vector2 a,b;
        };
    };
};
// union has always 1 member, that means both structs use the same memory
void printVector(const Vector2& vector) {
    cout << "x: " << vector.x << " y: " << vector.y << endl;
}

int main() {
    Vector4 vector = {1.2f, 3.2f, 4.3f, 5.3f};
    printVector(vector.a);
    printVector(vector.b);
    vector.z = 24.2f;
    cout << ":::::::::::::::::\n";
    printVector(vector.a);
    printVector(vector.b);
    return 0;
}
```

## Singletons

```cpp
#include <iostream>
class Random {
public:
    // for a Singleton class we need to delete the copy constructor so no copy of the object is created
    Random(const Random&) = delete;
    // singleton core, gets always the same instance of the object
    static Random& Get()
    {
        // if we would delete default constructor this wouldnt work here
        static Random instance;
        return instance;
    }

    static float floatRandom() {return Get().floatInternal();}

private:
    Random() {} // constructor has to be private, so we dont create more instances (no delete because we need atleast 1)
    float floatInternal() {return randomFloatNumber;}

    float randomFloatNumber = 0.227f;
};

int main() {
    float num = Random::floatRandom();
    std::cout << num << "\n";
    return 0;
}
```
