# Wellness Mobile and Web Application

An Android app for logging exercise, earning activity points, and sharing updates with sports communities. A companion web dashboard lets administrators publish health tips and moderate community posts.

## From a workout to a record

After a 30-minute run, a member opens **My Activity**, chooses **Running**, selects **30 minutes**, and saves. The session appears in their history and adds **200 points** to their balance. The Android app assigns points by duration: 100 for 1–20 minutes, 200 for 21–40 minutes, and 300 for 41–60 minutes.

Logging a session and sharing it are separate choices. In **Communities**, the same member can open the running group, write a caption, add a photo, or respond to someone else's post.

## What each role can do

| Area | Member in the Android app | Administrator in the web dashboard |
| --- | --- | --- |
| Health tips | Read the home feed and share a tip through Android's share menu. | Publish a tip or remove one from the feed. |
| Activities | Add a session and review dated records and reward points. | — |
| Communities | Browse groups, publish photo posts, like posts, and leave comments. | Review community posts and delete a post when needed. |
| Accounts | Register, sign in with email or Google, edit profile details, reset a password, and find customer support. | Sign in, view registered users, and sign out. |

## Screenshots

**Android activity history.** The emulator capture shows three running sessions and the 400-point balance they earned.

<img src="assets/screenshots/activity-history.png" width="285" alt="My Activity on Android with three running records worth 100, 200, and 100 points">

**Administrator dashboard.** Health tips and member posts have separate moderation screens. Select either image for a full-size view.

| Manage published health tips | Review community posts |
| --- | --- |
| [![Health tips table with an Add New Post control and a delete action for each row](assets/screenshots/admin-health-tips.png)](assets/screenshots/admin-health-tips.png) | [![Community posts with captions, image previews, and delete actions](assets/screenshots/admin-community.png)](assets/screenshots/admin-community.png) |

<details>
<summary>Mobile interface designs from the project portfolio</summary>

| Sign-in and the home feed | Recording an activity | From a community to its posts |
| --- | --- | --- |
| ![Annotated design linking login to the health tips feed](assets/screenshots/home-design.png) | ![Activity design showing the history, category selector, and duration selector](assets/screenshots/record-design.png) | ![Community design showing the group list and a running post with Like and Comment actions](assets/screenshots/community-design.png) |

</details>

## How it works

The Android client uses Java, XML layouts, and fragments for its four main tabs. The companion dashboard uses PHP and Laravel. Both surfaces use Firebase, so a tip published on the web can appear in the Android home feed.

### Frontend flow

```mermaid
flowchart TD
    member["Member sign-in"] --> tabs["Android navigation"]
    tabs --> home["Home · read or share a tip"]
    tabs --> activity["My Activity"]
    activity --> log["Select activity and minutes"]
    log --> history["Updated history and points"]
    tabs --> groups["Communities"]
    groups --> thread["Open a group to post, like, or comment"]
    tabs --> profile["Profile · edit details, reset password, or find support"]
    admin["Administrator sign-in"] --> dashboard["Web dashboard"]
    dashboard --> tips["Publish or remove health tips"]
    dashboard --> moderation["Review or remove community posts"]
    dashboard --> users["View registered users"]
```

### Backend flow

```mermaid
flowchart TD
    android["Android client"] -->|Member sign-in| auth["Firebase Authentication"]
    auth -->|Signed-in user ID| android
    android -->|Save session and update points| records["Realtime Database · UsersActivity and Users"]
    records -->|History and point balance| android
    android -->|Upload a post photo| storage["Firebase Storage"]
    storage -->|Image download URL| android
    android -->|Save posts, likes, and comments| social["Realtime Database · community data"]
    web["Laravel admin dashboard"] -->|Review or remove posts| social
    web -->|Read member profiles| records
    web -->|Publish or remove tips| feed["Realtime Database · Admin Post"]
    feed -->|Health tip updates| android
```

## Project and report

- Year **2022**, **5001CEM Software Engineering** course.
- Contribution: Android navigation, activity history, and reward points. Administrator dashboard included tools for publishing health tips, moderating community posts, and reviewing user profiles (individual portfolio documents three Agile sprints covering interface design, implementation, and automated testing).

[Read the final report (PDF)](https://drive.google.com/file/d/1BULQx4gsDo05bWZz-KrX4XdtcerfGc-Q/view?usp=sharing) 

---

Showcase text and flowcharts © 2026 Lau Wan Jing. All rights reserved.
