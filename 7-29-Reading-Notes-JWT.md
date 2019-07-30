Questions for class: 
How does single sign in work?
     -Where is the log in info stored when you tell your browser it's okay to remember and how does that interact with the sign in where it will keep you signed in permanently? 

               **-When you should use a JWT:**

- Authorization, after logging in each request sent will have a JWT
- Information exchange, JWTs can be signed to verify that they are who they say they are and the signature is created using the payload so you would know if the payload has been tampered with. 

             **Structure of a JWT**
      Each component is separated by a period
- Header: made of two parts, the type of token (JWT) and the signing alg used. 
- Payload: contains the claims
- Signature: created by running the payload through an algorithm 
