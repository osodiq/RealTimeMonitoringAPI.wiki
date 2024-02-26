**Description**
Instructions:
1. Kindly attempt all the challenges below.
2. Make use of Python Django.
3. To send email, you can use a Gmail account.
4. Document your APIs.
5. There is no need for any front-end code.
6. Present your work as a public GitHub repository or an archive.
Challenge
- Build a simple real-time transaction monitoring API: This system should be 
able to evaluate policies and trigger webhooks or send notifications via email 
when certain conditions are met.
- Input for policy evaluation should be a timer trigger or a http webhook.
- Output should be sending an email or triggering a webhook.
Policies:
1. The transaction amount is greater than 5,000,000.
2. Transaction from a particular user occurs within a timing window of less than 
1 minute.
3. Transaction is attributed to a new user.
4. Transaction is happening between a regular user and previously flagged user.
5. Transaction amount exceeds the amount for a given tier.
Note: Come up with all the endpoints you will need to achieve this

Programming Language:  C#, 
Target Framework:  .NET 6.0

**1.1 Create User Registration Endpoint**

Endpoint: POST /api/user/registration.
Description: User is the first activity. It is only a registered user that can create transaction. Upon successful creation, an email notification containing UserID and secret will be sent to the user registered userName (email address).
Request Body:
{
  "userName": "sodiqolayemi9@gmail.com",
  "fullName": "Sodiq Quadre"
}
Response body: Status 201 Created if successful. 
{
  "userId": "1bfd6d62-72a3-43fb-95e6-38b6ed318a11",
  "secret": "HF-apUQqnQENEMzKx35cNQEzWYsgKVO2",
  "description": "Registration was successful"
}

**1.2 Get All Created user Endpoint**

Endpoint: GET/user
Description: Display all the list of registered user.
Response: Status 200 Ok if successful.
[
  {
    "id": 2,
    "userId": "ed1821a4-4457-49d9-b0c3-2076731d871e",
    "userName": "titiola422@gmail.com",
    "fullName": "Ryan Kelvin",
    "secret": "$2a$10$0s1Uy.0D13rZkMvVPyMDNOj3KiSfqRdlMCNdnCgBTVYOisMjlGF3a",
    "isFlagged": false,
    "dateCreated": "2024-02-24T23:39:52.6312066",
    "dateUpDated": "2024-02-24T23:39:52.6312099"
  },
  {
    "id": 4,
    "userId": "1bfd6d62-72a3-43fb-95e6-38b6ed318a11",
    "userName": "sodiqolayemi9@gmail.com",
    "fullName": "Sodiq Quadre",
    "secret": "$2a$10$UOwgyfMrY3BktSJE/wP/GuYL2L57bNsdaivUgAiZcwJ5SbZyBqPj6",
    "isFlagged": false,
    "dateCreated": "2024-02-25T05:38:54.2978399",
    "dateUpDated": "2024-02-25T05:38:54.297841"
  }
]

**1.3 Get User by userId Endpoint**

Endpoint: GET/user/{userId}
Description: This endpoint return a single user by userId.
Response: Status 200 Ok if successful.
{
  "id": 4,
  "userId": "1bfd6d62-72a3-43fb-95e6-38b6ed318a11",
  "userName": "sodiqolayemi9@gmail.com",
  "fullName": "Sodiq Quadre",
  "secret": "$2a$10$UOwgyfMrY3BktSJE/wP/GuYL2L57bNsdaivUgAiZcwJ5SbZyBqPj6",
  "isFlagged": false,
  "dateCreated": "2024-02-25T05:38:54.2978399",
  "dateUpDated": "2024-02-25T05:38:54.297841"
}

**1.4 Update user name by userId Endpoint**

Endpoint: PUT/user/{userId}/{userName}
Description: This endpoint update the username by userId.
Response: Status 200 Ok if successful.
true

**1.5 Update user full name by userId Endpoint**

Endpoint: PUT/user/{userId}/{fullName}
Description: This endpoint update the user full name username by userId.
Response: Status 200 Ok if successful.
true

**1.6 Delete user by userId Endpoint**

Endpoint: Delete/user/{userId}
Description: This endpoint Delete user by userId.
Response: Status 204 NoContent if successful.

**2.0 Transaction** 

**2.1 Create User Transaction Endpoint**

Endpoint: POST /api/Transaaction/transaction
Description: Endpoint for submitting transaction, evaluate policies and send email notifications when condition met. 
Request Body:
{
  "userId": "1fc78cfc-5749-4de3-a077-8fadf5f169db",
  "amount": 8000000
}
Response body: Status 201 Created if successful. 
true

**2.2 Get All Created transaction Endpoint**

Endpoint: GET/Transaction
Description: Display all the list of created transactions.
Response: Status 200 Ok if successful.
[
  {
    "id": 3,
    "userId": "fbb021e4-6273-4d7e-b0db-d4a0acbb2f71",
    "amount": 500000000000000,
    "dateCreated": "2024-02-24T19:50:02.2830357",
    "dateUpDated": "2024-02-24T19:50:02.2830375",
    "isFlagged": true,
    "isEmailSent": true,
    "transactionTier": "tier3",
    "isDeleted": false
  },
  {
    "id": 4,
    "userId": "fbb021e4-6273-4d7e-b0db-d4a0acbb2f71",
    "amount": 20000000,
    "dateCreated": "2024-02-25T00:53:36.9883156",
    "dateUpDated": "2024-02-25T00:53:36.9883172",
    "isFlagged": true,
    "isEmailSent": true,
    "transactionTier": "tier3",
    "isDeleted": false
  },
  {
    "id": 5,
    "userId": "ed1821a4-4457-49d9-b0c3-2076731d871e",
    "amount": 6000000000000000,
    "dateCreated": "2024-02-25T02:21:00.9796389",
    "dateUpDated": "2024-02-25T02:21:00.9796406",
    "isFlagged": true,
    "isEmailSent": true,
    "transactionTier": "tier3",
    "isDeleted": false
  },
  {
    "id": 6,
    "userId": "1fc78cfc-5749-4de3-a077-8fadf5f169db",
    "amount": 6666666666600000,
    "dateCreated": "2024-02-25T06:22:50.9661361",
    "dateUpDated": "2024-02-25T06:22:50.9661381",
    "isFlagged": true,
    "isEmailSent": true,
    "transactionTier": "tier3",
    "isDeleted": false
  },
  {
    "id": 7,
    "userId": "1fc78cfc-5749-4de3-a077-8fadf5f169db",
    "amount": 6666666666600000,
    "dateCreated": "2024-02-25T06:41:21.1712665",
    "dateUpDated": "2024-02-25T06:41:21.1712685",
    "isFlagged": true,
    "isEmailSent": true,
    "transactionTier": "tier3",
    "isDeleted": false
  }
]

**2.3 Get transaction by transactionId Endpoint**

Endpoint: GET/Transaction/{transactionId}
Description: This endpoint return a single transaction by transactionId.
Response: Status 200 Ok if successful.
{
  "id": 7,
  "userId": "1fc78cfc-5749-4de3-a077-8fadf5f169db",
  "amount": 6666666666600000,
  "dateCreated": "2024-02-25T06:41:21.1712665",
  "dateUpDated": "2024-02-25T06:41:21.1712685",
  "isFlagged": true,
  "isEmailSent": true,
  "transactionTier": "tier3",
  "isDeleted": false
}

**2.4 Delete transaction by transactionId Endpoint**

Endpoint: Delete/Transaction/{transactionId}
Description: This endpoint Delete transaction by transactionId.
Response: Status 204 NoContent if successful.

**3.0 Models**
**3.1 Transaction Model**
public class Transaction
{
    [Key]
    [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
    public int Id { get; set; }
    public Guid UserId { get; set; }
    public decimal Amount { get; set; }
    public DateTime DateCreated { get; set; } = DateTime.Now;
    public DateTime? DateUpDated { get; set; } = DateTime.Now;
    public bool? IsFlagged { get; set; } = false;
    public bool? IsEmailSent { get; set; } = false;
    public string? TransactionTier { get; set; } = "tier1";
    public bool? IsDeleted { get; set; } = false;
}

**3.2 User Model**
 public class User
 {
     [Key]
     [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
     public int Id { get; set; }
     public Guid UserId { get; set; } = Guid.NewGuid();
     public string UserName { get; set; }
     public string FullName { get; set; }
     public string Secret { get; set; }
     public bool? IsFlagged { get; set; } = false;
     public DateTime DateCreated { get; set; } = DateTime.Now;
     public DateTime? DateUpDated { get; set; } = DateTime.Now;
 }
