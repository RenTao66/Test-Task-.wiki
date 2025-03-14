> * **Functional Testing:**
> * 1. Successful login with a valid e-mail and password
> * 2. Login with an e-mail containing a dot before @ (example.test@mail.com)
> * 3. Login with an e-mail containing numbers (example123@mail.com)
> * 4. Login with an e-mail containing special characters (example+test@mail.com) 
> * 5. Login with an e-mail containing an underscore (example_test@mail.com)
> * 6. Login with an e-mail from various domain extensions (.com, .ru, .org, .io, etc.)
> * 7. Login with an e-mail written in different cases (EXAMPLE@MAIL.COM → example@mail.com)
> * 8. Login using copy-paste for e-mail input
> * 9. Login after a successful password recovery
> * 10. Login with the "Remember Me" option enabled, checking session persistence
> * 11. Login after manually logging out
> * 12. Login with a non-existent e-mail
> * 13. Login with an incorrect password
> * 14. Login with empty e-mail and password fields
> * 15. Login with an empty e-mail but a filled password field
> * 16. Login with an empty password but a filled e-mail field
> * 17. Login with spaces at the beginning and end of the e-mail (example@mail.com)
> * 18. Login with an e-mail missing the @ symbol (examplemail.com)
> * 19. Login with an e-mail missing the domain extension (example@mail)
> * 20. Login with an e-mail containing two @ symbols (example@@mail.com)
> * 21. Login with an e-mail containing spaces (exam ple@mail.com)
> * 22. Login with an e-mail containing forbidden characters (exam!ple@mail.com)
> * 23. Login with an e-mail containing multiple consecutive dots (example..test@mail.com)
> * 24. Login with an excessively long e-mail 

> * **Edge Cases:**
> * 25. Login with a single-character e-mail (a@mail.com)
> * 26. Login with an e-mail in another language (нова@пошта.юа)

> * **Validation**
> * 27. Verify the functionality of the "Forgot Password" option
> * 28. Validate password recovery e-mail delivery
> * 29. Ensure the password reset link works (one-time use, expiration time, invalid link behavior)
> * 30. Ensure the password is not passed in the URL

> * **UI/UX Testing**
> * 31. Check placeholder text in e-mail and password fields
> * 32. Check error messages display
> * 34. Test "Login" button functionality
> * 35. Test the "Show Password" button
> * 36. Check page language changes
> * 37. Ensure the Enter key submits the login form

> * **Cross-Browser Testing**
> * 38. Test login functionality in different browsers (Chrome, Firefox, Safari, Edge, Opera)
> * 39. Test login with cookies enabled/disabled

> * **Integration Testing**
> * 40. Verify login integration with the database
> * 41. Check the correct sending of e-mails for password recovery
> * 42. Validate correct JWT token generation upon login
> * 43. Ensure automatic session logout and token revocation
> * 44. Test Google authentication 
> * 45. Test "Not yet a customer?" redirects to the registration page