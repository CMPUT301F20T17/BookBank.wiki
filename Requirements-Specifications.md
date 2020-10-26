## User Stories - Accompanied by a rationale below

- [Books](#books)
  
- [User Profile](#user-profile)
  
- [Searching](#searching)

- [Requesting](#requesting)
- [Accepting](#accepting)
- [Borrowing](#borrowing)
- [Returning](#returning)
- [Photographs](#photographs)
- [Location](#location)

***
  
## Books
 - ### US 01.01.01
|Aspect        |                                                                                                                                         |                                            
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner, I want to add a book in my books, each denoted with a clear,suitable description (at least title, author, and ISBN).|                                          
| Rational             | Requires being able to add a Book Document to a Books Collection in Firebase (Firestore)  |
| Story Points         | 1                                                                                                                                 |
| Risk Level           | Low                                                                                                                                 |

- ### US 01.02.01
|Aspect        |                                                                                                                                         |                                            
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner, I want the book description by scanning it off the book (at least the ISBN).                                        |                                          
| Rational             | Requires Barcode API and matching ISBN search results from Firestore                                                                                                                                  |
| Story Points         |  3                                                                                                                               |
| Risk Level           |  Low                                                                                                                               |

- ### US 01.03.01
|Aspect        |                                                                                                                             |                                            
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner or borrower, I want a book to have a status to be one of: available, requested, accepted, or borrowed.               |                                          
| Rational             | updating a field in the Book Model                                                |
| Story Points         | 1
| Risk Level           | Low                                              |

- ### US 01.04.01
|Aspect        |                                                                                                                             |                                            
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers.|                                          
| Rational             |  Involves separate queries for books with owner Id's and book with BorrowerId's                                               |
| Story Points         |2
| Risk Level           |   Medium                                            |

- ### US 01.05.01
|Aspect        |                                                                                                                             |                                            
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner, I want to view a list of all my books, filtered by status.                                                          |                                          
| Rational             |  involves search query from Firestore database                                                |
| Story Points         |  1
| Risk Level           |  Low                                             |

- ### US 01.06.01
|Aspect        |                                                                                                                             |                                            
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner, I want to view and edit a book description in my books.                                                             |                                          
| Rational             |  Invloves querying and updating information in Firestore                                               | 
| Story Points         |2
| Risk Level           | Medium                                              |

- ### US 01.07.01
|Aspect        |                                                                                                                                         |                                            
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner, I want to delete a book in my books.                                                                                |                                          
| Rational             |involved deleting a book in Firestore and all Book Photographs in Firebase (Storage) that are linked to it                                                 |
| Story Points         |1
| Risk Level           |Low                                               |


***


## User Profile
- ### US 02.01.01
|Aspect        |                                                                                                                                         |                                            
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner or borrower, I want a profile with a unique username and my contact information.|                                          
| Rational             | involves authentication with Firebase Auth and Profile details stored in Firebase Firestore                                                |
| Story Points         |  1                                                                                                                               |
| Risk Level           |  Low                                                                                                                              |

- ### US 02.02.01
|Aspect        |                                                                                                                                         |                                            
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner or borrower, I want to edit the contact information in my profile.                                        |                                          
| Rational             |    involves updating profile information in Firestore                                                                                                                             |
| Story Points         |  1                                                                                                                               |
| Risk Level           | Low                                                                                                                                |

- ### US 02.03.01
|Aspect        |                                                                                                                             |                                            
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner or borrower, I want to retrieve and show the profile of a presented username.               |                                          
| Rational             |     involves search query from Firestore database                                            |
| Story Points         | 1
| Risk Level           |         low                                      |


***


## Searching
- ### US 03.01.01
|Aspect        |                                                                                                                                         |                                            
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As a borrower, I want to specify a keyword, and search for all books that are not currently accepted or borrowed whose description contains the keyword.|                                          
| Rational             |  Involves a search query from Firestore involving the status attribute in books                                               |
| Story Points         |  2                                                                                                                               |
| Risk Level           |  Medium                                                                                                                               |

- ### US 03.02.01
|Aspect        |                                                                                                                                         |                                            
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As a borrower, I want search results to show each book with its description, owner username, and status.                                                                          
| Rational             |   involves querying respective attributes in Firestore from Book                                                                                                                              |
| Story Points         |   1                                                                                                                              |
| Risk Level           |  Low


***


## Requesting
 - ### US 04.01.01
|Aspect        |                                                                                                                              |                                                      
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As a borrower, I want to request a book that is not currently accepted or borrowed.                                         
| Rational             |  Involves creating request object in Firestore                                            
| Story Points         | 1                                                                                                                                
| Risk Level           | Low                                                                                                                                

- ### US 04.02.01
|Aspect        |                                                                                                                                  |                                                   
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As a borrower, I want to view a list of books I have requested, each book with its description, owner username, and status.                                                                       
| Rational             |     Get requested book list for user from firestore                                                                                                                            
| Story Points         |    1                                                                                                                             
| Risk Level           |      low                                                                                                                           

- ### US 04.03.01
|Aspect        |                                                                                                                                   |                                      
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner, I want to be notified of a request.                                                        
| Rational             |  Send Notification and request                                                
| Story Points         |2
| Risk Level           | Medium                                              

- ### US 04.04.01
|Aspect        |                                                                                                                                      |                                   
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner, I want to view all the requests on one of my books.                                          
| Rational             |  Query all requests for a given owned book                                               
| Story Points         |1
| Risk Level           |  Low                                             


***


## Accepting
 - ### US 05.01.01
|Aspect        |                                                                                                                              |                                                      
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner, I want to accept a request on one of my books. (Any other requests on the book are declined.)                                        
| Rational             |  Accept current request and delete all other requests for that book in firestore                                            
| Story Points         |  1                                                                                                                               
| Risk Level           |  Medium                                                                                                                               

- ### US 05.02.01
|Aspect        |                                                                                                                                  |                                                   
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner, I want to decline a request on one of my books.                                                                       
| Rational             | delete request in Firestore                                                                                                                                
| Story Points         | 1                                                                                                                                
| Risk Level           |  Low                                                                                                                               

- ### US 05.03.01
|Aspect        |                                                                                                                                   |                                      
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As a borrower, I want to be notified of an accepted request.                                                      
| Rational             |   Send Notification with message to borrower                                             
| Story Points         |   1
| Risk Level           |    Low                                           

- ### US 05.04.01
|Aspect        |                                                                                                                                      |                                   
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username.                                        
| Rational             | Request books from Firestore where user is the borrower                                                
| Story Points         | 2
| Risk Level           |  Medium


***


## Borrowing
- ### US 06.01.01
|Aspect        |                                                                                                                              |                                                      
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed.                                       
| Rational             |  Use Barcode API to scan book and update Book in Firebase                                            
| Story Points         |  3                                                                                                                               
| Risk Level           |  High                                                                                                                               

- ### US 06.02.01
|Aspect        |                                                                                                                                  |                                                   
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.                                                                     
| Rational             |   Use Barcode API to scan book and update Book in Firebase                                                                                                                               
| Story Points         |     3                                                                                                                            
| Risk Level           |    High                                                                                                                             

- ### US 06.03.01
|Aspect        |                                                                                                                                   |                                      
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username.                                                      
| Rational             |   query all book from firebase where the user is the borrower                                              
| Story Points         |  2
| Risk Level           |   Medium

***


## Returning
- ### US 07.01.01
|Aspect        |                                                                                                                              |                                                      
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available.                                       
| Rational             |     Use Barcode API to scan book and update Book in Firebase                                         
| Story Points         |     3                                                                                                                            
| Risk Level           |     High                                                                                                                            

- ### US 07.02.01
|Aspect        |                                                                                                                                  |                                                   
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.                                                                
| Rational             |      Use Barcode API to scan book and update Book in Firebase                                                                                                                           
| Story Points         |      3                                                                                                                           
| Risk Level           |      High


***


## Photographs
- ### US 08.01.01
|Aspect        |                                                                                                                              |                                                      
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner, I want to optionally attach a photograph to a book of mine.                                       
| Rational             |   Set up cloud storage to store images, and reference them to books in Firestore                                           
| Story Points         |    2                                                                                                                             
| Risk Level           |    Low                                                                                                                             

- ### US 08.02.01
|Aspect        |                                                                                                                                  |                                                   
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner, I want to delete any attached photograph for a book of mine.                                                                    
| Rational             |     delete book photograph reference in firestore and delete image in Firebase Storage                                                                                                                            
| Story Points         |     2                                                                                                                            
| Risk Level           |     Low                                                                                                                            

- ### US 08.03.01
|Aspect        |                                                                                                                                   |                                      
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner or borrower, I want to view any attached photograph for a book.                                                     
| Rational             | involves setting up cloud storage for photos and cloud firestore for book photograph references                                                
| Story Points         | 2
| Risk Level           | Low  


***


## Location
- ### US 09.01.01
|Aspect        |                                                                                                                              |                                                      
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book.                                       
| Rational             |  set location parameters on request in Firestore, also involves using google Maps API                                            
| Story Points         |  2                                                                                                                               
| Risk Level           |  Medium                                                                                                                               

- ### US 09.02.01
|Aspect        |                                                                                                                                  |                                                   
|--------------|:---------------------------------------------------------------------------------------------------------------------------------------:|
| Use Case Description |As a borrower, I want to view the geo location of where to receive a book I will be borrowing.                                                                    
| Rational             |retrieve location information from request in Firestore                                                                                                                                 
| Story Points         | 1                                                                                                                                
| Risk Level           | Medium





