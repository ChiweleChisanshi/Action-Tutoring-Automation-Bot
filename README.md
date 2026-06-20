# Action Tutoring Automation Bot

## Overview

This project is an RPA and automation project designed for Action Tutoring at the University of Oklahoma. The bot automates parts of the tutoring appointment process, including tutoring request intake, confirmation emails, appointment reminders, post-session review requests, sentiment analysis, and follow-up alerts for negative feedback.

The goal of this project was to reduce repetitive manual communication and make the tutoring process more organized, reliable, and easier to manage.

## Business Problem

Tutoring services often require repeated administrative communication. Staff or tutors may need to manually check student requests, record appointment details, send confirmation emails, remind students before sessions, and ask for feedback after the session.

These tasks are important, but they can become repetitive and easy to forget when many students need support, especially during exams, assignments, and project deadlines.

The main problems this project addresses are:

- Manual appointment tracking
- Missed or delayed confirmation emails
- Missed reminder emails
- Lack of structured feedback collection
- Difficulty identifying students who had a negative tutoring experience
- Repetitive administrative work for tutors or staff

## Project Goal

The goal of the bot is not to replace tutors. The goal is to automate the routine administrative steps around tutoring so tutors can focus more on helping students.

The bot was designed to:

- Collect tutoring request information
- Store appointment details in a tracker
- Send confirmation emails
- Send reminder emails before sessions
- Send post-session review forms
- Analyze review responses using sentiment analysis
- Alert staff when a review appears negative

## Tools Used

- Microsoft Forms
- Power Automate
- Google Sheets
- Outlook Email
- AI Builder Sentiment Analysis
- RPA workflow design

## Bot Workflow

### Flow 1: Tutoring Request Intake and Confirmation

The first flow starts when a student submits the Action Tutoring Session Request Form.

The form collects information such as:

- Student name
- OU email address
- Course or subject
- Topic they need help with
- Assignment description
- Preferred tutoring date
- Preferred tutoring time
- Session type
- Platform preference
- Additional notes

After the form is submitted, Power Automate gets the response details, stores the information in a Google Sheets tracker, and sends a confirmation email to the student.

This helps make sure the student receives an immediate response after submitting a request.

### Flow 2: Appointment Reminder

The second flow sends appointment reminders.

This flow uses a scheduled recurrence trigger. It checks the tutoring tracker for upcoming sessions and sends a reminder email if a session is coming up and a reminder has not already been sent.

After the reminder is sent, the tracker is updated so the bot does not send duplicate reminders.

The reminder email includes:

- Course or subject
- Tutoring topic
- Session date
- Session time
- Session type
- Preparation reminder

### Flow 3: Post-Session Review Request

The third flow sends a review form after the tutoring session.

This flow checks the tracker for completed sessions where a review form has not yet been sent. It then emails the student a link to the Action Tutoring Session Review Form.

The review form asks students to provide feedback about the tutoring session, including what helped, what could be improved, and whether they would book another session.

### Flow 4: Sentiment Analysis and Follow-Up Alert

The fourth flow runs when a student submits the review form.

Power Automate collects the review response and sends the written review text to the sentiment analysis action. The sentiment result can be positive, negative, neutral, or mixed.

If the sentiment result is negative, the bot sends a follow-up alert email to the tutor or staff member. The alert includes:

- Student name
- Student email
- Course or subject
- Session rating
- Sentiment result
- Review text
- What the student understood better
- What could be improved
- Suggested follow-up action

This allows staff to follow up quickly when a student may have had a poor experience.

## Technical Challenge

During testing, Flow 4 originally attempted to update the same Google Sheets tracker with review details and sentiment results. However, the Google Sheets connector began showing throttling errors.

The error occurred because too many Google Sheets actions were being used during testing, including Get rows, Apply to each, and Update row. The connector returned a 429 error, which means too many requests were being sent to the Google Sheets API.

To fix the issue, Flow 4 was simplified. Instead of updating Google Sheets again, the flow focuses on the most important business action: identifying negative feedback and sending a follow-up alert email.

This made the bot more reliable while still meeting the main business requirement.

## Maintenance Plan

To keep the bot working correctly, the following maintenance steps are recommended:

- Check Power Automate run history weekly
- Review failed or throttled runs
- Make sure Microsoft Forms fields have not changed
- Confirm that Google Sheets columns still match the flow
- Check that confirmation, reminder, and review statuses are updating correctly
- Avoid running scheduled flows too frequently during testing
- Pause testing if Google Sheets throttling occurs
- Limit tracker access to authorized staff only
- Review negative sentiment alerts manually before taking action

Human review is important because sentiment analysis may not always understand context, sarcasm, or mixed feedback.

## Screenshots

This repository includes screenshots of:

- Action Tutoring request form
- Flow 1 confirmation email
- Flow 2 reminder email
- Flow 3 review request email
- Flow 4 sentiment analysis process
- Negative feedback follow-up alert email

## Skills Demonstrated

- RPA workflow design
- Power Automate automation
- Microsoft Forms integration
- Google Sheets tracking
- Email automation
- AI Builder sentiment analysis
- Business process improvement
- Troubleshooting connector limits
- Testing and debugging
- Documentation
- Process analysis
- Maintenance planning

## What I Learned

This project helped me understand how automation can improve a repetitive business process. I learned that RPA works best when it supports employees instead of replacing them.

The bot does not tutor students or make final decisions about student feedback. Instead, it handles repetitive tasks such as collecting information, sending emails, requesting feedback, and flagging negative reviews.

I also learned that automation needs to be practical and reliable. The Google Sheets throttling issue showed that adding more automation steps is not always better. A simpler flow that runs successfully is more valuable than a complex flow that fails often.

Overall, this project strengthened my understanding of automation, process improvement, RPA maintenance, and how technology can support better service delivery.

