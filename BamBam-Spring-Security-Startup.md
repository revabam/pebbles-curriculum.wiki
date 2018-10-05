# Bam Spring Security
<p> We wanted to use Spring Security to integrate with AWS Cognito since cognito was already handling client-side authentication and authorization. The type of system we put into place was token-based authentication. When a user logins, cognito will generate a token called a jwt that will be sent to server side for spring security to further verify and check if the token is authentic. In this project there's a package called security that contains all of the classes used for setting up and using spring security. The authorizationServer class is not necessary since cognito is generating the tokens. In bootstrap.yml, this is where we tell spring security what cognito user pool it's dealing with. The jwtSecurityConfig class is where we override spring security's default configuration, and where you can do manual configuration. The jwtAutoConfiguration class handles the algorithm that will extract the authentication detail from the token and declare whether or not it's eligible for further processing. The awsCognitoJwtAuthenticationFilter class is where the last step of filtration occurs in which the authentic tokens will have access to an endpoint and its protected resources and non-authentic tokens will be denied access to that endpoint. <br>
The latest branch it's on is feature/testing. When we tested in postman we would receive a 403 error with a message of access denied if user was not login and a token was not given. There needs to be more testing done with an authenticated user to full proof spring security and know for sure it is properly working with bambam's cognito user pool. Everything is set into place to do further tweaking and testing so good luck with solidifying the integration between spring security and aws cognito. </p> 

Branch:
https://github.com/revabam/pebbles-curriculum/tree/feature/testing

# Some helpful links:
<p>
https://docs.spring.io/spring-security/site/docs/5.0.0.RELEASE/reference/htmlsingle/#what-is-acegi-security

https://spring.io/guides/topicals/spring-security-architecture/#_web_security

https://auth0.com/docs/api-auth/which-oauth-flow-to-use

https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-tokens-verifying-a-jwt.html

http://sivatechlab.com/secure-rest-api-using-spring-security-oauth2-jwt/

http://intellitech.pro/tutorial-1-spring-security-authentication-using-token/

https://gofore.com/en/spring-boot/
</p>