As a busy professional, I want to receive daily 5-minute exercise snack reminders.
As a wellness curious user, I want to access a beginner's guide to meditation.
As a health enthusiast, I want to log my daily water intake so that I can ensure I am staying adequately hydrated.
As a user focused on diet, I want to find recipes that are clearly labeled for gut health.
As a community member, I want to join a group challenge, a 30-day sleep challenge.

Scenario: Successful account creation with a valid email and password
Given the user is on the sign-up page
When the user enters a valid email address and secure password
And confirms the password
And accepts the terms of service
Then the user account should be successfully created
And the user should be redirected to the personalization setup page

Scenario: Password reset initiated via email
Given I am on the login page
And I click on the "Forgot Password?" link
When I enter my registered email address and I click the "Send Reset Link" button
Then an email with a unique reset link should be sent to my email address and I should see a confirmation message on the screen

Scenario: Activity data syncs from a wearable device
Given I have connected my fitness tracker to my account and I have been active today
When the app syncs with my tracker (or I manually trigger a sync)
Then my daily steps count should update on my dashboard and I should receive a notification if I meet my daily goal

Scenario: Successfully logging a 10-minute meditation session
Given I am on the "Mindfulness" dashboard
When I complete a 10-minute guided meditation
Then the session is recorded in my activity history and my "mindful minutes" streak is updated and I should see positive reinforcement messaging

Scenario: Searching for content related to 'sleep'
Given I am on the main content library page
When I enter "sleep" into the search bar and I click the search icon
Then a list of articles, guides, and videos related to "sleep" should be displayed and the results should be sorted by relevance
