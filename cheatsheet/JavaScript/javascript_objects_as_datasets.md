# JavaScript Objects as Datasets

## Practical reference: inspect, traverse, group, count, and modify object data

This guide uses object datasets similar to a hospital management system.
Examples use native loops and object methods; they avoid `map()`,
`filter()`, and `reduce()`.

## 1. Object fundamentals

An object stores key-value pairs:

``` javascript
const doctor = {
  name: "Dr. Kumar",
  experience: 15,
  salary: 120000,
  available: true
};
```

-   `doctor` is the object.
-   `name`, `experience`, `salary`, and `available` are keys
    (properties).
-   `"Dr. Kumar"`, `15`, `120000`, and `true` are values.

A dataset can contain multiple records:

``` javascript
const doctors = {
  DOC101: { name: "Dr. Kumar", department: "Cardiology", salary: 120000 },
  DOC102: { name: "Dr. Priya", department: "Neurology", salary: 110000 },
  DOC103: { name: "Dr. Raj", department: "Cardiology", salary: 75000 }
};
```

`DOC101` is a record key. `doctors.DOC101` is a record object.
`doctors.DOC101.name` is a value inside that record.

## 2. Access properties

### Dot notation

Use when the property name is known:

``` javascript
console.log(doctor.name);
```

### Bracket notation

Use when the key is dynamic or stored in a variable:

``` javascript
console.log(doctor["name"]);

const property = "experience";
console.log(doctor[property]);
```

Important difference:

``` javascript
const property = "name";

console.log(doctor.property); // Looks for a literal property named "property"
console.log(doctor[property]); // Reads the property named "name"
```

When traversing datasets, the loop variable contains a key, so use
bracket notation:

``` javascript
for (const doctorId in doctors) {
  console.log(doctors[doctorId].name);
}
```

## 3. Object.keys(), Object.values(), and Object.entries()

Use this example:

``` javascript
const student = {
  name: "Arun",
  age: 21,
  department: "CSE"
};
```

### `Object.keys(obj)`

Returns an array of the object's own enumerable string-keyed property
names:

``` javascript
console.log(Object.keys(student));
// ["name", "age", "department"]
```

Use it when you need property names or need to count the properties:

``` javascript
const keys = Object.keys(student);
console.log(keys.length); // 3

for (let i = 0; i < keys.length; i++) {
  console.log(keys[i]);
}
```

### `Object.values(obj)`

Returns an array of the values of the object's own enumerable
string-keyed properties:

``` javascript
console.log(Object.values(student));
// ["Arun", 21, "CSE"]
```

Use it when you need values but do not need their keys:

``` javascript
for (const value of Object.values(student)) {
  console.log(value);
}
```

For a dataset containing record objects:

``` javascript
for (const doctor of Object.values(doctors)) {
  console.log(doctor.name);
}
```

### `Object.entries(obj)`

Returns an array of key-value pairs. Each pair is a two-element array:

``` javascript
console.log(Object.entries(student));
// [["name", "Arun"], ["age", 21], ["department", "CSE"]]
```

Use it when you need both key and value:

``` javascript
for (const [key, value] of Object.entries(student)) {
  console.log(key, value);
}
```

### Comparison

  -----------------------------------------------------------------------------------
  Method                  Returns                 Example
  ----------------------- ----------------------- -----------------------------------
  `Object.keys(obj)`      Array of keys           `["name", "age"]`

  `Object.values(obj)`    Array of values         `["Arun", 21]`

  `Object.entries(obj)`   Array of `[key, value]` `[["name", "Arun"], ["age", 21]]`
                          pairs                   
  -----------------------------------------------------------------------------------

These methods return arrays; they do not modify the original object.

## 4. Traverse an object

### `for...in`: iterate over keys

``` javascript
for (const key in student) {
  console.log(key);
  console.log(student[key]);
}
```

For a dataset:

``` javascript
for (const doctorId in doctors) {
  console.log("ID:", doctorId);
  console.log("Name:", doctors[doctorId].name);
}
```

`for...in` visits enumerable string properties, including inherited
enumerable properties. To restrict processing to properties owned by the
object:

``` javascript
for (const key in student) {
  if (Object.hasOwn(student, key)) {
    console.log(key, student[key]);
  }
}
```

### `for...of`: iterate over iterable values

A plain object is not directly iterable with `for...of`:

``` javascript
// TypeError for a plain object:
// for (const item of doctors) {}
```

Convert its properties to an array first:

``` javascript
for (const doctorId of Object.keys(doctors)) {
  console.log(doctorId);
}

for (const doctor of Object.values(doctors)) {
  console.log(doctor.name);
}

for (const [doctorId, doctor] of Object.entries(doctors)) {
  console.log(doctorId, doctor.name);
}
```

  Requirement               Suitable approach
  ------------------------- -------------------------------------------
  Need object keys          `for...in` or `for...of Object.keys(obj)`
  Need object values        `for...of Object.values(obj)`
  Need both key and value   `for...of Object.entries(obj)`
  Need array elements       `for...of array`
  Need array index          Traditional `for` loop

## 5. Check whether a property exists

### `in`

Checks own and inherited properties:

``` javascript
console.log("name" in student); // true
console.log("marks" in student); // false
```

Useful when checking whether a group has already been created:

``` javascript
const grouped = {};
const category = "Cardiology";

if (!(category in grouped)) {
  grouped[category] = {};
}
```

### `Object.hasOwn()`

Checks whether the property belongs directly to the object:

``` javascript
console.log(Object.hasOwn(student, "name")); // true
console.log(Object.hasOwn(student, "toString")); // false
```

  Check                           Own property   Inherited property
  ----------------------------- -------------- --------------------
  `"key" in obj`                           Yes                  Yes
  `Object.hasOwn(obj, "key")`              Yes                   No

## 6. Add, update, and delete

``` javascript
// Add
student.city = "Chennai";
student["college"] = "ABC College";

// Update
student.age = 22;

// Delete
delete student.college;
```

Add a record to a dataset:

``` javascript
doctors.DOC109 = {
  name: "Dr. Nila",
  department: "Pediatrics",
  salary: 90000
};
```

Update and delete records:

``` javascript
doctors.DOC109.salary = 95000;
delete doctors.DOC109;
```

## 7. Nested objects

A nested object is an object stored as a value inside another object:

``` javascript
const hospital = {
  doctors: {
    DOC101: { name: "Dr. Kumar", experience: 15 },
    DOC102: { name: "Dr. Priya", experience: 12 }
  }
};
```

Access nested values:

``` javascript
console.log(hospital.doctors.DOC101.name);
```

Traverse nested records:

``` javascript
for (const doctorId in hospital.doctors) {
  const doctor = hospital.doctors[doctorId];
  console.log(doctorId, doctor.name, doctor.experience);
}
```

Use `Object.values()` when the record IDs are not needed:

``` javascript
for (const doctor of Object.values(hospital.doctors)) {
  console.log(doctor.name);
}
```

If an object contains multiple sections, inspect the shape of each
section before assuming every section can be traversed in the same way.

## 8. Count records and properties

Count records in a dataset:

``` javascript
const doctorCount = Object.keys(doctors).length;
```

Count properties in one record:

``` javascript
const propertyCount = Object.keys(doctors.DOC101).length;
```

Count with a loop:

``` javascript
let count = 0;

for (const doctorId in doctors) {
  if (Object.hasOwn(doctors, doctorId)) {
    count++;
  }
}
```

`Object.keys(obj).length` counts the object's own enumerable
string-keyed properties.

## 9. Group records

Group doctors by department:

``` javascript
const doctors = {
  DOC101: { name: "Dr. Kumar", department: "Cardiology" },
  DOC102: { name: "Dr. Priya", department: "Neurology" },
  DOC103: { name: "Dr. Raj", department: "Cardiology" }
};

function groupDoctorsByDepartment() {
  const result = {};

  for (const doctorId in doctors) {
    const doctor = doctors[doctorId];
    const department = doctor.department;

    if (!(department in result)) {
      result[department] = [];
    }

    result[department].push(doctor);
  }

  return result;
}

console.log(groupDoctorsByDepartment());
```

Result shape:

``` javascript
{
  Cardiology: [
    { name: "Dr. Kumar", department: "Cardiology" },
    { name: "Dr. Raj", department: "Cardiology" }
  ],
  Neurology: [
    { name: "Dr. Priya", department: "Neurology" }
  ]
}
```

General grouping pattern:

``` javascript
if (!(groupName in result)) {
  result[groupName] = [];
}

result[groupName].push(record);
```

Group by two properties, such as doctor and appointment status:

``` javascript
const grouped = {};

for (const appointmentId in appointments) {
  const appointment = appointments[appointmentId];
  const doctorId = appointment.doctorId;
  const status = appointment.status;

  if (!(doctorId in grouped)) {
    grouped[doctorId] = {};
  }

  if (!(status in grouped[doctorId])) {
    grouped[doctorId][status] = [];
  }

  grouped[doctorId][status].push(appointmentId);
}
```

This creates a nested structure like:

``` javascript
{
  DOC101: {
    Completed: ["A101", "A104"],
    Cancelled: ["A111"]
  }
}
```

## 10. Frequency counting

Frequency counting means counting how many times each value occurs.

Count doctors by department:

``` javascript
const departmentCount = {};

for (const doctorId in doctors) {
  const department = doctors[doctorId].department;

  if (!(department in departmentCount)) {
    departmentCount[department] = 0;
  }

  departmentCount[department]++;
}
```

Count values in an array:

``` javascript
const diseases = ["Asthma", "Diabetes", "Asthma", "Fever"];
const frequency = {};

for (const disease of diseases) {
  if (!(disease in frequency)) {
    frequency[disease] = 0;
  }

  frequency[disease]++;
}

console.log(frequency);
// { Asthma: 2, Diabetes: 1, Fever: 1 }
```

Frequency pattern:

``` javascript
if (!(value in frequency)) {
  frequency[value] = 0;
}

frequency[value]++;
```

## 11. Find minimum and maximum records

Find the highest-paid doctor in each department:

``` javascript
const highestPaid = {};

for (const doctorId in doctors) {
  const doctor = doctors[doctorId];
  const department = doctor.department;

  if (
    !(department in highestPaid) ||
    doctor.salary > highestPaid[department].salary
  ) {
    highestPaid[department] = {
      doctorId: doctorId,
      name: doctor.name,
      salary: doctor.salary
    };
  }
}
```

The key pattern is: if the group does not exist, or the current value is
greater than the stored value, replace the stored record. For a minimum,
use `<` instead of `>`.

## 12. Totals and averages

Total salary:

``` javascript
let totalSalary = 0;

for (const doctorId in doctors) {
  totalSalary += doctors[doctorId].salary;
}
```

Average salary:

``` javascript
let total = 0;
let count = 0;

for (const doctorId in doctors) {
  total += doctors[doctorId].salary;
  count++;
}

const average = count === 0 ? 0 : total / count;
```

Total salary by department:

``` javascript
const salaryByDepartment = {};

for (const doctorId in doctors) {
  const doctor = doctors[doctorId];
  const department = doctor.department;

  if (!(department in salaryByDepartment)) {
    salaryByDepartment[department] = 0;
  }

  salaryByDepartment[department] += doctor.salary;
}
```

## 13. Convert between objects and arrays

Object to keys:

``` javascript
const keys = Object.keys(student);
```

Object to values:

``` javascript
const values = Object.values(student);
```

Object to entries:

``` javascript
const entries = Object.entries(student);
```

Entries back to an object:

``` javascript
const pairs = [
  ["name", "Arun"],
  ["age", 21]
];

const newStudent = Object.fromEntries(pairs);
```

`Object.fromEntries()` takes an iterable of key-value pairs and creates
a new object.

## 14. Copy objects

### Shallow copy with spread syntax

``` javascript
const original = { name: "Arun", age: 21 };
const copy = { ...original };
```

### Shallow copy with `Object.assign()`

``` javascript
const copy = Object.assign({}, original);
```

A shallow copy copies the outer object, but nested objects remain shared
references:

``` javascript
const original = {
  name: "Arun",
  address: { city: "Chennai" }
};

const copy = { ...original };
copy.address.city = "Bangalore";

console.log(original.address.city); // "Bangalore"
```

### Deep copy with `structuredClone()`

For supported structured-cloneable data:

``` javascript
const deepCopy = structuredClone(original);
```

A deep copy duplicates nested data too. `structuredClone()` cannot clone
every possible JavaScript value, such as functions.

## 15. Merge objects

With spread syntax:

``` javascript
const personal = { name: "Arun", age: 21 };
const academic = { department: "CSE", year: 3 };

const combined = { ...personal, ...academic };
```

With `Object.assign()`:

``` javascript
const combined = Object.assign({}, personal, academic);
```

When a key occurs in multiple source objects, the later source
overwrites the earlier value.

## 16. JSON and objects

JSON is a text format for exchanging structured data. It is not itself a
JavaScript object.

Parse JSON text into a JavaScript value:

``` javascript
const jsonText = '{"name":"Arun","age":21}';
const data = JSON.parse(jsonText);

console.log(data.name);
```

Convert a JavaScript value into JSON text:

``` javascript
const jsonAgain = JSON.stringify(data);
```

Pretty-print JSON:

``` javascript
console.log(JSON.stringify(data, null, 2));
```

JSON has stricter syntax and supported value types than JavaScript
objects.

## 17. Common mistakes

### Mistake: using dot notation with a variable key

``` javascript
const key = "name";

console.log(student.key);  // Looks for literal property "key"
console.log(student[key]); // Reads property "name"
```

### Mistake: comparing an object with a number

``` javascript
const grouped = {
  Cardiology: { salary: 120000 }
};

// Wrong: grouped.Cardiology is an object.
// if (grouped.Cardiology > 100000) {}

// Correct:
if (grouped.Cardiology.salary > 100000) {}
```

### Mistake: treating a plain object as an array

``` javascript
// A plain object is not directly iterable with for...of.

// Correct:
for (const doctor of Object.values(doctors)) {
  console.log(doctor.name);
}
```

### Mistake: not initializing a group

``` javascript
const grouped = {};

// Create the array before pushing:
if (!("Cardiology" in grouped)) {
  grouped.Cardiology = [];
}

grouped.Cardiology.push(doctor);
```

### Mistake: deleting the entire group instead of one record

``` javascript
delete grouped.Cardiology;             // Deletes the entire group
delete grouped.Cardiology.DOC101;      // Deletes one record inside the group
```

### Mistake: confusing the record key and record value

``` javascript
for (const doctorId in doctors) {
  console.log(doctorId);               // DOC101
  console.log(doctors[doctorId].name); // Dr. Kumar
}
```

## 18. Quick reference

  Requirement                        Use
  ---------------------------------- --------------------------------
  Get keys                           `Object.keys(obj)`
  Get values                         `Object.values(obj)`
  Get key-value pairs                `Object.entries(obj)`
  Build object from pairs            `Object.fromEntries(pairs)`
  Iterate over object keys           `for...in`
  Iterate over values                `for...of Object.values(obj)`
  Iterate over key-value pairs       `for...of Object.entries(obj)`
  Check own or inherited property    `"key" in obj`
  Check own property only            `Object.hasOwn(obj, "key")`
  Add or update property             `obj[key] = value`
  Delete property                    `delete obj[key]`
  Count own enumerable string keys   `Object.keys(obj).length`
  Shallow copy                       `{ ...obj }`
  Merge objects                      `{ ...obj1, ...obj2 }`
  Parse JSON text                    `JSON.parse(text)`
  Convert to JSON text               `JSON.stringify(value)`
  Deep clone supported data          `structuredClone(value)`

## 19. Practice exercises

Use your hospital dataset with `departments`, `doctors`, `patients`, and
`appointments`.

### Basic

1.  Print all doctor IDs using `Object.keys()`.
2.  Print all doctor records using `Object.values()`.
3.  Print doctor IDs and names using `Object.entries()`.
4.  Count patients using `Object.keys()`.
5.  Check whether `DOC105` exists.
6.  Check whether `salary` is an own property of `DOC101`.

### Intermediate

7.  Create a new object containing only available doctors.
8.  Create an object containing doctor IDs and salaries.
9.  Group doctors by department.
10. Count patients by city.
11. Count the frequency of each disease.
12. Find the highest-paid doctor in each department.
13. Calculate average salary by department.
14. Group appointments by status.

### Advanced

15. Group appointments by doctor and then by status.
16. Create a report for each doctor with completed appointment count and
    total fees.
17. Find patients who have appointments with more than one doctor.
18. Find the department with the highest completed appointment revenue.
19. Create a new object containing only patient name, age, and city.
20. Deep-copy the hospital dataset, change a nested value, and verify
    that the original remains unchanged.

## 20. How to approach any object-dataset problem

Before writing code, identify:

1.  Is the data an array or an object?
2.  What are the keys?
3.  What do the values contain: primitives, arrays, or nested objects?
4.  Do you need keys, values, or both?
5.  Is the task filtering, grouping, counting, or calculating?

Choose the traversal method based on those answers. Understanding the
data structure is the first step in solving dataset problems.

## References

The language behavior in this guide is based primarily on MDN's
JavaScript reference:

-   [Object.keys()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/keys)
-   [Object.values()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/values)
-   [Object.entries()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries)
-   [Object.fromEntries()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/fromEntries)
-   [for...in](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...in)
-   [Property ownership and
    enumerability](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Enumerability_and_ownership_of_properties)
