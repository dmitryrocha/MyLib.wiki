## Person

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

## Reader

```dart
class Reader extends Person {
	List<Book> wishList;
	List<Book> rentedList;
}
```

## Employee

```dart
class Employee extends Person {
	int idEmployee;
	double salary;
	Date startDate;
	Date endDate;
}
```

## Book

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
## Genre Enum

```dart
enum GenreEnum {comedy, technology, drama, horror, romance, ...}
```

## Publishing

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
