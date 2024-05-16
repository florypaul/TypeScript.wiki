        
        interface Person {
            name: string;
            age: number;
            email?: string; // Optional property
            readonly id: number; // Readonly property
        }

// Example object that conforms to the Person interface

        const person1: Person = {
            name: "Alice",
            age: 30,
            id: 1
        };

// This will give an error because 'id' is missing

        const person2: Person = {
            name: "Bob",
            age: 25
        };

// This will give an error because 'id' cannot be reassigned

        person1.id = 2;

Person is an interface that describes the shape of a person object. It has properties like name, age, email (which is optional denoted by ?), and id (which is readonly).