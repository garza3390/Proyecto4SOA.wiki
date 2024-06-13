| Service      | Language | Description                                                                                               |
|--------------|----------|-----------------------------------------------------------------------------------------------------------|

| Food Recommendations | Python | Triggered by HTTP requests. It processes incoming requests by extracting parameters from the URL, specifically type and value, which are then normalized to lowercase for consistent comparison. The function attempts to load data from a JSON file named db.json, which contains information about different categories of food items like main dishes, drinks, and desserts.  The microservice attempts to load data from a JSON file named db.json, which contains information about different categories of food items like main dishes, drinks, and desserts. 
|--------------|----------|-----------------------------------------------------------------------------------------------------------|

| Manage Reservations | Python |  Retrieves all available reservation schedules, providing users with recommendations based on current availability. By analyzing existing booking data, this function offers personalized suggestions for optimal time slots, enhancing the overall user experience. Facilitates modifications to the reservation system by adjusting available hours and updating booking slots on selected days. This function enables real-time adjustments to the schedule.  
|--------------|----------|-----------------------------------------------------------------------------------------------------------|

| Front end | Node|  Manages specific aspects of a web or mobile application's user interface, breaking down the presentation into smaller, self-contained components that can be developed, deployed, and scaled independently. Each frontend microservice can take care of particular functionalities such as handling user forms, data visualization, authentication, and other user interactions.
|--------------|----------|-----------------------------------------------------------------------------------------------------------|

| Hours recommendation | Python |  It provides personalized recommendations on optimal times for various activities based on user data and preferences. 
|--------------|----------|-----------------------------------------------------------------------------------------------------------|

| Add booking spaces | Python |  It offers personalized recommendations on optimal times for various activities and allows the reservation of the necessary spaces to carry them out.
|--------------|----------|-----------------------------------------------------------------------------------------------------------|

| Delete Booking| Python |  Removes a booking request from the user, this can be done by the app administrator.
|--------------|----------|-----------------------------------------------------------------------------------------------------------|

| Feelings feedback | Python |  It is the microservice in charge of connecting with the google sentiment analysis API and return based on a text the sentiment level in order to fire the user with an emoji depending on the state of the sentiment.
|--------------|----------|-----------------------------------------------------------------------------------------------------------|

| AES security | Python |  Provides advanced data encryption using the Advanced Encryption Standard (AES). This microservice ensures that sensitive information, such as personal, financial and communication data, is encrypted before being stored or transmitted, guaranteeing its confidentiality and integrity. 
|--------------|----------|-----------------------------------------------------------------------------------------------------------|


