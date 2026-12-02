---
title: Timed questions
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Questions can be timed in Avni. If you want the user to fill some set of questions after a particular time then you can mark the page as a timed page and specify the time when the questions on the page should be visible. You also set the stay time which forces user to fill all those questions in the mentioned time frame.

## Steps to configure timed questions

Any page can be marked as timed. It is important that you specify the start time and stay time for the timed pages. The start time indicates that the page should start at the provided time and the stay time will keep the question visible till the specified time. Once the stay time is over screen automatically moves to the next page.

1. In App Designer, open **Forms** and open the form.
2. Expand the page (form element group) that should be timed.
3. Tick **Timed Page**.
4. Enter the two times for the page, both in **seconds**:

   | Field | What it means |
   |---|---|
   | **Start time (Seconds)** | How long after the user taps **Start** the questions on this page appear. Until then the page shows only the timer. Use `0` to show the questions as soon as the timer starts. |
   | **Stay time (Seconds)** | How long the questions stay on screen once they appear. When it reaches zero, the app moves to the next page on its own. |

5. Click **Save**.

<Image title="timed_page.png" alt={1809} src="https://files.readme.io/cf86f77-timed_page.png">
  Example of the timed page in the form
</Image>

**Example:** Start time `60` and Stay time `120`. The user taps **Start**, waits one minute, the phone vibrates and the questions appear, and after two more minutes the app moves to the next page.

> 📘 **Always fill both times.**
> A page with **Timed Page** ticked but no Start time or Stay time does not work as expected in the field app. Fill both fields for every timed page.

## What the user sees in the field app

1. On a timed page, the app shows a **Start** button instead of the questions.
2. After the user taps **Start**, a timer counts up from `00:00:00`.
3. When the start time is reached, the phone vibrates and the questions appear, with a countdown of the stay time next to the timer.
4. When the stay time reaches zero, the app moves to the next page. On the last page, the timer stops.
