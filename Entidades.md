# Entidades

```dart
class Person {
	int id;
	String name;
	String pronomes;
	String cpf;
	String address;
	String phone;
	String username;
	String password;
	String email;
	Date createdAt;
	Date updatedAt;
}
```

```dart
class Reader extends Person {
	List<Book> wishList;
	List<Book> rentedList;
}
```

```dart
class Employee extends Person {
	int idEmployee;
	double salary;
	Date startDate;
	Date endDate;
}
```

```dart
class Book {
	int id;
	String title;
	String author;
	Publishing publishing;
	int edition;
	int code;
	GenreEnum genre;
	bool isAvailable;
	Date lastRentedIn;
	List<Reader> readers;
}
```

```dart
enum GenreEnum {comedy, technology, drama, horror, romance, ...}
```

```dart
class Publishing {
	int id;
	String name;
	String address;
	String phone;
	String cnpj;
	String email;
	String nameContactPerson;
	List<Book> books;
}
```
