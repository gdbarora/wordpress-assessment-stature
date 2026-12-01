
# WordPress Developer – Technical Assignment

**Position:** WordPress Developer  
**Experience Level:** 0–3 Years  
**Estimated Working Time:** 2–3 Hours

## 1. Assignment Overview

This assignment is designed to evaluate your understanding of WordPress development, PHP, debugging, problem-solving, and your ability to approach real-world development requirements.

We are more interested in how you think, approach problems, and make technical decisions than simply whether you can write code.

There may be multiple valid approaches to a problem. We encourage you to explain your reasoning and any assumptions you make.

---

## 2. Scenario – Event Registration System

Imagine you are working on a WordPress website that manages events.

The website already has a custom post type called `event`. Each event contains the following custom fields:

- `event_capacity` – Maximum number of participants allowed.
- `event_date` – Date of the event.

The client wants to introduce an event registration feature with the following requirements:

1. Only logged-in users can register for an event.
2. A user cannot register for the same event more than once.
3. Registration must stop when the event reaches its maximum capacity.
4. The administrator should be able to view the users registered for each event.
5. Users should receive a confirmation email after successful registration.

Your task is to analyze and implement the core registration functionality.

---

## 3. Task 1 – Requirement Analysis & Technical Planning

Before writing code, explain how you would approach this requirement.

Answer the following questions:

1. What information would you need to clarify with the client before starting development?
2. How would you store event registrations in WordPress?
   - WordPress post meta?
   - Custom database table?
   - Another approach?

   Explain your choice and why.
3. How would you prevent a user from registering for the same event multiple times?
4. How would you ensure that the event capacity is not exceeded?
5. What could happen if two users try to register for the last available seat at almost the same time?
6. Where would you place the registration functionality: theme, custom plugin, or another location? Explain your choice.

You do not need to implement anything for this section. We want to understand your reasoning.

---

## 4. Task 2 – Debugging & Code Review

Consider the following code, which was written to handle event registration:

```php
add_action('wp_ajax_register_for_event', 'register_for_event');

/**
 * Handle event registration.
 *
 * @return void
 */
function register_for_event()
{
    $user_id = $_POST['user_id'];
    $event_id = $_POST['event_id'];

    update_post_meta(
        $event_id,
        'registered_users',
        $user_id
    );

    wp_send_json_success();
}
```

The code appears to work, but it has several security, functional, and logical issues.

### Your tasks

1. Identify as many problems as you can in the above implementation.
2. Explain what could go wrong because of each problem.
3. Explain how you would investigate and debug this code if it were already running on a live website.
4. Describe how you would improve the implementation.

Consider security, validation, duplicate registrations, event capacity, data storage, and concurrent registrations.

You do not need to rewrite the complete implementation for this section. Focus on identifying problems and explaining your solutions.

---

## 5. Task 3 – Practical Implementation

Now implement the core event registration handler.

Your implementation should satisfy the following requirements:

- Only logged-in users can register.
- Accept an event ID as input.
- Validate that the event exists and is a valid `event` post.
- Prevent duplicate registrations.
- Check whether the event has reached its maximum registration capacity.
- Register the current logged-in user.
- Return an appropriate success or error response.

### Implementation Guidelines

- Use WordPress coding standards and built-in WordPress functions wherever appropriate.
- Follow appropriate security practices.
- Validate and sanitize incoming data.
- Handle errors gracefully.
- Write readable, maintainable code.

You only need to implement the backend registration handler. You do not need to build the frontend form, styling, or email functionality.

You may choose AJAX, REST API, or another suitable WordPress approach. Briefly explain your choice.

---

## 6. Task 4 – Handling Changing Requirements

After implementing the registration system, the client introduces two additional requirements.

### Requirement A – Registration Cancellation

Users should be able to cancel their event registration.

### Requirement B – Waiting List

If an event reaches its maximum capacity, additional users should be able to join a waiting list.

When a registered user cancels their registration, the next eligible user from the waiting list should receive the available seat.

### Your tasks

Answer the following:

1. What changes would you make to your existing data structure?
2. How would you handle the transition of a user from the waiting list to a confirmed registration?
3. What would happen if multiple users attempt to claim the same newly available seat?
4. Would your original implementation need significant changes to support these requirements? Explain.

You do not need to implement these additional features. We want to understand how you think about extending an existing solution.

---

## 7. Assumptions & Additional Considerations

You may make reasonable assumptions wherever requirements are unclear.

Please document those assumptions in your technical explanation.

You are not expected to build a complete WordPress website or production-ready plugin. Focus on the requested functionality and demonstrate your approach through clear, maintainable code.

---

## 8. Important Notes

- AI tools such as ChatGPT, Claude, GitHub Copilot, and official documentation are permitted.
- You must understand the code and technical decisions in your submission.
- You may be asked to explain, modify, or extend your implementation during the technical discussion.
- If you cannot complete a particular task, explain your approach and what you would do next.
- Mention which tools you used and approximately how much actual time you spent on the assignment.

We value clear thinking, practical problem-solving, code quality, and the ability to explain your decisions.

---

**STATURE IT**  
[https://www.statureit.com](https://www.statureit.com)
