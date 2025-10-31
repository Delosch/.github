<!-- Thank you for your contribution! Please fill out this template completely. -->

## Description

- What is the purpose of this change? (e.g., "This PR adds the new primary button component as defined in the design spec.")  
- What is the business value? (e.g., "This is a core component needed for the login and registration pages.")  
- Related Ticket: (Link to the Trello/Jira/Notion ticket, e.g., `Resolves HR-125`)  

## How to Test This

Please provide a clear set of steps for the reviewer to manually test your changes.

### Example: UI Component

1. Go to the `/login` page.  
2. You should see the new "Login" button.  
3. Click the button and verify the loading spinner appears.  
4. Go to the `/register` page and see the same button.  

### Example: API Endpoint

1. Run the server and `POST` to the `/api/auth/login` endpoint with the following body:  

```
{ 
   "email": "test@test.com", "password": "wrong",
   "password": "wrong"
}
```


2. Verify you receive a `401 Unauthorized` response.  

## Visuals (Screenshots/GIFs)

This is the most important part for UI.

- Before: (Screenshot of the old UI)  
- After: (Screenshot of the new UI)  
- Mobile View: (Screenshot of your component on a small screen)  

<div align="center" style="font-size: 11px">You can drag-and-drop images and GIFs directly into the PR body on GitHub.</div>
