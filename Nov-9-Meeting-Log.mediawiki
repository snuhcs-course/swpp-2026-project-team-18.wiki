## Agenda: Iteration 4 launch; Feedback on HE session and further todos

* Made draft UI changes in response to HE session
  * Proposal of guidance slides upon registration
    * Response from the feedback that specifically stated it would be helpful if a tutorial was provided
  * Proposal of "quick select", "previous route", "most frequently used route"
    * Response from the feedback that wanted ease of use
  * Proposal of landing screen restructure + bottom menu(with tab buttons)
    * Response from the feedback that stated the landing page provided too much information and that it was difficult to navigate around the app
  * Proposal of edit alarm functionality
    * Response from the feedback that stated it was inconvenient that the users mandatorily had to follow the provided alarm setting
  * Proposal of altering time select UI from dial to number drag -> possibility of leaving this to settings/preferences
    * Response from the feedback that stated the dial UI was not intuitive enough
  * Proposal of UI mending(readability, bulkiness)

* Edit previous bug of changing password not sending verification code to user
  * Setted up a Brevo account connected temporarily to a private email account, and added environment variables to the server
  * Tested that the email sends a verification code, tested that the code expires after 10 minutes, tested that the changed account allows proper log-in and that the previous password is now blocked
