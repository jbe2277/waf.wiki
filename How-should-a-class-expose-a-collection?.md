Exposing collections is a task that developers have to implement very often. A lot variations exist on how to expose collections. I believe that the following approach should be advantageous for most scenarios.


#### Example 1

    public class AddressBook
    {
        private readonly List<Contact> contacts;
    
        public AddressBook()
        {
            this.contacts = new List<Contact>();
        }
    
        public IReadOnlyList<Contact> Contacts { get { return contacts; } }
    
        public void AddContact(Contact contact)
        {
            contacts.Add(contact);
        }
    
        public void RemoveContact(Contact contact)
        {
            contacts.Remove(contact);
        }
    }

* **Do** use the interface IReadOnlyList\<T\> or IReadOnlyCollection\<T\> to expose a collection. 
    * Use IReadOnlyList\<T\> if the item order is important and deterministic. 
    * Use IReadOnlyCollection\<T\> if the item order is not important. 
* **Do** provide methods for manipulating the collection. 
    * This way you keep the control about manipulating the collection. 
    * The methods could do more than just calling the respective collection method.  
      _Example:_ In some scenarios Add could be responsible to set a unique name to the newly added item. 
* **Avoid** using the interface IEnumerable\<T\> to expose a collection.
    * This interface does not define any guarantee that multiple enumerations perform well. If the IEnumerable\<T\> represents a query then every enumeration execute the query again. Developers that get an instance of IEnumerable\<T\> do not know if it represents a collection or a query.  
      _Note:_ ReSharper has a code inspection rule for “Possible multiple enumeration of IEnumerable”.


#### Example 2

    // This example shows how you should NOT expose a collection!
    public class AddressBook
    {
        public AddressBook()
        {
            Contacts = new List<Contact>();
        }
        
        // Property should not expose the concrete collection type and avoid providing a public setter.
        public List<Contact> Contacts { get; set; }
    }

* **Do** not expose a collection with its concrete type. 
    * If you need to replace the collection type then this is a breaking change. Changing the collection type might become necessary to improve the performance. 
    * You lose the control about manipulating the collection. If external code gets the concrete collection type then it can manipulate the collection directly. 
* **Avoid** that external code can replace the collection instance from outside.
    * External code should not be responsible to choose the best collection type for the class.


#### Scenario: Threading

The IReadOnlyCollection interfaces indicates that code working with this instance cannot (or should not via casting) manipulate the collection. However, it does not indicate that the collection does not change anymore. With threading it is important that the collection does not change anymore because of possible race conditions. In this case have a look at the Immutable Collections which target this scenario.


#### Further readings
* [MSDN Immutable Collections.](http://msdn.microsoft.com/en-us/library/dn385366.aspx)
* [MSDN Blog: Read only, frozen, and immutable collections.](http://blogs.msdn.com/b/andrewarnottms/archive/2011/08/22/read-only-frozen-and-immutable-types-and-collections.aspx)
* [ReSharper Code Inspection Wiki: Possible multiple enumeration of IEnumerable.](https://confluence.jetbrains.com/display/ReSharper/Possible%20multiple%20enumeration%20of%20IEnumerable)
