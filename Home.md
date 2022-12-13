Welcome to the codebyabhi-oop- wiki!
nested class - Nested class
A nested class is a class that is declared in another class.
The outside class is called enclosing class and inside class is called nested class.
The nested class is also a member variable of the enclosing class and has the same access
rights as the other members.
The member functions of the enclosing class have no special access to the members of a
nested class
#include <iostream>

using namespace std;
class A
{
public:
  class B
  {
  private:
    int a, b;
  public:
    void getdata ()
    {
      cout << "enter value of a&b :" << endl;
      cin >> a >> b;


    }
    void putdata ()
    {

      cout << "a =" << a << endl << "b =" << b;


    }


  };
};

int
main ()
{
  // cout<<"Hello World";
  cout << "nested classes in c++" << endl;
  A::B obj;
  obj.getdata ();
  obj.putdata ();

  return 0;
}
