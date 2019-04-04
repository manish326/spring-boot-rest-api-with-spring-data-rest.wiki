# Spring Data Rest

## **Problem-**

We saw earlier project how to create a Rest API for employee.

`public interface EmployeeService {`

	`public List<Employee> findAll();`
	
	`public Employee findById(int theId);`
	
	`public void save(Employee theEmployee);`
	
	`public void deleteById(int theId);`
	
`}`

We also need to create service implementation class for the service interface.

What if we need to create a rest API for other entity. for exa Customer, Product, Student, Book etc.

We have to repeat the same code again and again.

## **Solution:**

Need to create a Rest API on the fly and use my existing JpaRepository(entity, primary key) and give me 
all of the basic REST API CRUD features for free. 

Spring Data REST is the solution. 

leverages your existing JpaRepository.

Spring will give you a REST CRUD implementation for free. No code is required.

## **How Does it work:**

Spring Data REST will scan your project for JpaRepository.

Expose REST API for each entity type for your JpaRepository.

`public interface EmployeeRepository extends JpaRepository<Employee, Integer>{`

`}`

## **REST Endpoints:**

By Default, Spring Data Rest will create enpoints based on entity type.

Simple pluralized form.

first character is lowercase letter

Then just add an "s" to the entity.

For exa entity Employee will be /employees.

## **Development process:**

Add Spring data Rest into your POM file

`<dependency>`
	`<groupId>org.springframework.boot</groupId>`
	`<artifactId>spring-boot-starter-data-rest</artifactId>`
`</dependency>`

That's It! No code required.

## **Application Architecture:**

**Before Spring Data Rest -**

Employee Rest Controller -> Employee Service -> Employee Repository --> DB

**After Spring Data Rest:**

Spring data Rest (/employees) --> Employee Repository --> DB

## **Spring Data Rest - Configuration,Pagination and Sorting**

**Defining the application api base path in property file**

spring.data.rest.base-path=/magic-api

URL: http://localhost:8080/magic-api/employees

Specify Plural name/path with an annotation

`@RepositoryRestResource(path="members")`
`public interfaces EmployeeRepository extends JpaRepository<Employee, Integer>{`
`}`

URL: http://localhost:8080/members

## Pagination:

By Default,Spring Data Rest will return first 20 elements.

Page Size=20

You can navigate to the different pages of data using query param

http://localhost:8080//employees?page=0

http://localhost:8080//employees?page=1

## Sorting:
Sort By Name http://localhost:8080//employees?sort=lastName

Sort by first Name, desc http://localhost:8080//employees?sort=firstname,desc
