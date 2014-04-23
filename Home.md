# wjelement-cpp
## Lightweight C++ wrapper for wjelement
(with JSON Schema draft04 support)

wjelement-cpp provides a simple, lightweight wrapper around the excellent wjelement C library. The wrapper supports JSON Schema draft-04.

While wjelement is fast and memory-efficiency, this C++ wrapper makes it far more convenient to use and the code is easier to read.

The WJPP::Node class is to wjelement-cpp what WJElement (a pointer to a WJElementPublic structure) is to wjelement. You can pass a WJElement to a WJPP::Node constructor and you now have a C++ interface.

Here is a simple example:

    #include <wjelement++.h>
    #include <iostream>
    
    using namespace WJPP;
    using namespace std;
    
    int main(int argc, char** argv)
    {
      Node people = Node::parseJson("[{\"name\":\"john\",\"male\":true,\"children\":\"mary\",\"anna\",\"josh\"],\"age\":40,\"partner\":\"rosie\"},\"name\":\"rosie\",\"male\":false,\"children\":\"mary\",\"anna\",\"josh\"],\"age\":37,\"partner\":\"john\"}]");
      
      for (Node::iterator i = people.begin(); i != people.end(); i++)
      {
        Node person = *i;
        
        cout << "===============================================================================" << endl;
        cout << "Name:     " << person["name"] << endl;
        cout << "Age:      " << person["age"] << endl;
        cout << "Sex:      " << (person["male"].getBool() ? "male" : "female") << endl;
        cout << "Partner:  " << person["partner"] << endl;
        cout << "Kids:     ";
        
        Node kids = person["children"];
        
        for (Node::iterator j = kids.begin(); j != kids.end(); j++)
          cout << *j << " ";
        
        cout << endl;
      }
    
      people.discard(); // frees memory
    }

The WJPP::Node class simply wraps a WJElement. It is therefore highly efficient to pass a Node by value.

The wjelement library functions often return a WJElement which may be NULL. wjelement-cpp has many methods which return a Node even though the operation may potentially fail. For example, operator[](char*name) returns the Node of an object with the given name. So what happens if the message is sent to an Node which is not an object or the object doesn't have a property with the given name? The Node returned will wrap a NULL WJElement and therefore, operator!() will return true.

This allows you to write code like:

    Node x  = people[2]["children"]["partner"]["age"];
    if (x) { /* we'll never get here because x is NULL (or more correctly wraps a NULL WJElement) */}

This won't throw an exception even though people[2] already returns a Node that wraps a NULL WJElement.

wjelement-cpp does not use or even honour wjelement like selectors:

    people["[1].children"];  // returns a NULL Node
    people[1]["children"];   // fine

WJPP::Node implements a simple C++ standard library like non-const forward iterator. It works on all nodes, but unless the Node wraps an array or object, WJPP::Node::begin() will always return the same as WJPP::Node::end(). The iterator is the most efficient way to process each element in a collection. 

