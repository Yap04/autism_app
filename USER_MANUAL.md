# Autism Sports Training App — User Manual

## 1. System Overview & User Roles

The **Autism Sports Training App** is a comprehensive mobile and web platform designed to support children with Autism Spectrum Disorder (ASD) through specialized sports training. It connects parents with certified trainers, facilitates online/in-person/home-based bookings, tracks child progress, and provides centralized platform administration.

The system consists of two interfaces and three user roles:
1. **Parent (Mobile App)**: Manages child profiles and special needs tags, discovers certified trainers on an interactive map, books and pays for sessions, joins remote video calls, tracks child focus/energy progress, and reviews trainers.
2. **Trainer / Coach (Mobile App)**: Submits verification documents and completes onboarding assessments, manages availability and operating hours, accepts or rejects bookings, logs post-session student feedback, earns CPD badges, and withdraws earnings.
3. **Administrator (Admin Web Panel)**: Reviews trainer verification applications, monitors global appointments, approves trainer withdrawals, manages user accounts, publishes educational/assessment content, grants CPD points, resolves support tickets, and configures platform fees and SLA policies.

---

## 2. Getting Started (Authentication & Profile Setup)

### 2.1 Creating an Account
1. Launch the app and tap **Sign up** at the bottom of the login screen.
2. Under **I am a...**, select your role: **Parent** or **Coach**.
3. Enter your **Email Address** and **Password** (minimum 6 characters).
4. Tap **Create Account**.
5. Upon registration, you will be directed to the **Edit profile** screen to complete your personal information before accessing the main dashboard.

### 2.2 Signing In & Password Recovery
* **Sign In**: Enter your registered email and password, then tap **Sign In**. The app automatically routes you to the Parent Home, Trainer Home (or Verification/Academy gate), or Admin Web Panel based on your account role.
  * *Note: Suspended accounts cannot log in and will display an administrator suspension notice.*
* **Forgot Password**: Tap **Forgot Password?** on the login screen, enter your email address, and tap **Send Reset Link** to receive a password reset email.

### 2.3 Completing Your Profile (`Edit profile`)
To ensure smooth communication and accurate location matching, complete all required fields:
* **PERSONAL INFO**: Enter **Full name** (required), **Nickname** (optional), and select **Gender** (`Male`, `Female`, or `Other`).
* **CONTACT**: Your **Email address** is pre-filled (read-only). Enter your **Phone number** (digits only, with the `+60` Malaysia prefix).
* **ADDRESS**: Type your **Address** manually or tap **Pick location on map**, move the pin on the map to your desired location, and tap **Confirm Location**.
* **Profile Picture**: Tap the edit icon on your avatar to upload a photo from your gallery.
* Tap **Save changes** to continue.

---

## 3. Parent User Guide

The Parent interface features a 4-tab bottom navigation bar: **Home**, **Discover**, **Schedule**, and **Profile**.

### 3.1 Home Dashboard (`Home`)
* **Messages Shortcut**: Tap the chat bubble icon at the top right to open **Chats** (a red badge displays unread human messages).
* **Upcoming Appointment**: Displays your next confirmed (`Accepted`) session, including sport category, date/time, location, and trainer info. Tap **Chat with Coach** to message the trainer directly, or tap the card to open **Session Details**.
* **Child's Milestones**: Summarizes completed training progress across three cards:
  * **Total Sessions**: Number of completed sessions.
  * **Hours Trained**: Total hours completed.
  * **Current Streak**: Consecutive sessions completed within 14-day intervals.
* **Latest Session Insight**: Displays the most recent completed session's **Focus Score (`/5`)** and trainer remarks. Tap **View Full Report** to inspect full session details.
* **Resources for You**: Browse articles and videos curated for parents. Tap **View More** to open the full **Resources** library, where you can search by title, filter by type (**All**, **Article**, **Video**), and sort by date (**Newest**, **Oldest**).

### 3.2 Managing Children & Tracking Progress (`Manage Children`)
> **Important**: You must add at least one child profile before booking a session.

1. Go to **Profile** > **Manage Children**.
2. Tap **Add Child** (or tap the edit icon on an existing child card):
   * Optionally tap the photo circle to upload a profile picture.
   * Fill in **Child's Name**, **Age**, and **Gender** (`Male` / `Female`).
   * Select applicable **Special Needs & Traits** tags (e.g., `ASD Level 1`, `ASD Level 2`, `ASD Level 3`, `ADHD`, `Non-verbal`, `Sensory sensitive`, `High energy`, `Loves visual schedules`).
   * Add any **Additional Remarks for Trainer** (e.g., sensory preferences, rewards, or allergies).
   * Tap **Save Profile**.
3. **Performance Tracking**: Tap any child card in **Manage Children** to open **Performance Tracking**, which shows **Overall Average** progress bars (**Avg Focus** and **Avg Energy** out of 5) and a chronological **Session History** of all trainer feedback.

### 3.3 Discovering & Selecting a Trainer (`Discover`)
1. **Interactive Map**: View nearby active trainers pinned on Google Maps with their profile avatars. If location services are off, tap **Enable** on the prompt banner or tap the GPS icon to center the map on your location.
2. **Nearby Coaches Carousel**: Swipe horizontally below the map to view the closest trainers with distance (`m away` / `km away`), sports icons, average rating, and certification badge.
3. **Full Trainer List & Filtering**: Tap **View All** to open **Trainer List**. You can search by trainer name or tap the filter icon to filter **By Sport Category** (`All`, `Swimming`, `Football`, `Basketball`, `Tennis`, `Gymnastics`, `Yoga`, `Athletics`, `Badminton`).
4. **Trainer Public Profile**: Tap any trainer card or map marker to inspect:
   * Availability badge (`Available` / `Not Available`, or `Available at <time>` if temporarily paused).
   * Service mode indicator (`Home-based Available` or `Center-based Only`).
   * **Avg Rating**, **Reviews** count, **Sports** count, rating distribution bars, **ABOUT**, **SPORTS**, and anonymous parent **REVIEWS**.
   * Expand **Achievements** on trainer cards to view unlocked CPD certification badges.

### 3.4 Booking a Session & Payment (`Book a Session`)
On a trainer's card or public profile, tap **Book Now** / **Book a Session**:
1. **Book for Child**: Select the child profile from the dropdown.
2. **Select Sport**: Choose one of the trainer's offered sports.
3. **Session Type**:
   * **In-Person**: Conducted at the trainer's service location.
   * **Remote**: Conducted via in-app video call (receives the platform remote discount).
   * **Home-Based**: Shown only if the trainer enables home-based sessions. The trainer travels to your registered address; a **Travel Fee** set by the trainer may apply. *Note: Home-based sessions must be paid via Stripe (Session Credits cannot be used).*
4. **Operating Hours**: Review the trainer's weekly open hours and **Rest Day** schedule.
5. **Duration**: Select **1 Hour** (60 mins) or **2 Hours** (120 mins).
6. **Schedule**: Pick an available date (within the next 30 days on open days) and a start time within the trainer's operating hours. The calculated end time is displayed below.
7. **Repeat Booking**: Optionally book consecutive weekly slots from **1 Wk** up to **4 Wks**.
8. Tap **Review & Pay** to open the **Payment Summary** sheet:
   * Review **Session Fee**, **Duration**, **Repeats**, **Remote Discount** (if applicable), **Transport Fee** (if applicable), and **Total**.
   * Choose **Use Session Credit** (1 credit = 1 hour; disabled for Home-Based sessions or insufficient credits) or **Pay Per Session** (Stripe card payment).
9. Once confirmed, the booking enters **Pending** status. When accepted by the trainer, a local reminder notification is scheduled **2 hours before** the session (or immediately if less than 2 hours away).

### 3.5 Schedule, Rescheduling, Video Calls & Cancellation (`Schedule`)
Go to **Schedule** (`My Appointments`) to view the calendar (dates with bookings are marked with dots) and switch between **Pending**, **Upcoming**, and **Past** tabs.

* **Rescheduling (`Reschedule`)**:
  * Available for **Pending** and **Upcoming** sessions **more than 24 hours** before the start time (rescheduling is disabled within 24 hours).
  * Select a new open date and valid time, then tap **Confirm Reschedule**. The session status resets to **Pending** for trainer re-confirmation.
* **Joining a Remote Video Call (`Join Video Call`)**:
  * For **Accepted** remote sessions, open **Session Details** and tap **Join Video Call**.
  * In-call controls allow you to mute/unmute the microphone, toggle your camera, switch front/rear cameras, and end the call.
* **Cancelling a Session & Refund Policy (`Cancel Session`)**:
  Open **Session Details** on a `Pending` or `Accepted` session and tap **Cancel Session** to view the calculated refund under the platform SLA policy:
  * **Pending Session**: Free cancellation with a 100% full refund.
  * **Accepted Session (≥ 24 hours notice)**: Free cancellation with a 100% full refund (including any travel fee).
  * **Accepted Session (< 24 hours notice)**:
    * A late cancellation penalty (default **30%**) is applied to compensate the coach. For credit bookings, credits are forfeited; for Stripe bookings, the penalty is deducted (if cancelled less than **4 hours** before start time, the travel fee is also awarded to the trainer; otherwise, the travel fee is refunded).
    * **Sudden Meltdown? (Grace Period)**: Parents receive **1 free meltdown grace per month**. Checking this option grants a **100% full refund** even within 24 hours due to your child's sudden condition.

### 3.6 Rating & Reviewing a Trainer
Once a session is marked **Completed**, open **Session Details** to read the trainer's feedback and tap **Rate & Review Trainer**. Select a **1 to 5-star rating** (required) and optionally write a review (up to 300 characters), then tap **Submit Review**.

### 3.7 Parent Wallet & Credit Packages (`Wallet`)
Go to **Profile** > **Wallet**:
* View your **Training Credits** balance.
* Tap **Buy Credit Packages** to purchase discounted credit bundles via Stripe:
  * **Single Session**: 1 Credit — RM 80
  * **Starter Pack (POPULAR)**: 5 Credits — RM 380
  * **Pro Pack**: 10 Credits — RM 700
* View recent **Credit** and **Single Pay** transactions, or tap **View All History** to see all past records.

---

## 4. Trainer / Coach User Guide

### 4.1 Trainer Verification & Academy Onboarding
After signing up as a **Coach** and completing **Edit profile**, new trainer accounts are placed in a `Pending` verification state and must complete two steps before unlocking full access:
1. **Submit Application (`Become a Trainer`)**:
   * Enter your **Personal Bio** (`Your Experience` working with special needs children).
   * Select all **Sports You Teach**.
   * Tap **Add Images** under **IC & Certificates** to upload photos of your IC and coaching/special needs qualifications.
   * Tap **Submit Application**.
2. **Complete Onboarding Academy (`Academy`)**:
   * Once documents are submitted, your screen transitions to the onboarding **Academy**.
   * Review the **Learning Materials** and tap the **Final Assessment** link to complete the assessment form using your registered email.
   * Wait for an administrator to approve your application.
   * *If Rejected*: Logging in will return you to **Become a Trainer** with a red banner displaying the **Application Rejected** reason. Update your details/certificates and tap **Resubmit Application**.

---

Once approved, the Trainer interface features a 5-tab bottom navigation bar: **Home**, **Academy**, **Students**, **Schedule**, and **Profile**.

### 4.2 Trainer Home (`Home`)
* **Summary Today**: Displays **Available Slots** (out of a default 10 daily slots), **Today Sessions**, and **Total Members** (unique active students).
* **Profile Hidden Alert**: If you have not set your **Service Base Location**, a red warning banner appears (`Profile Hidden — Parents cannot book you until you set your Service Base Location`). Tap **Fix Now** to set it; you cannot accept booking requests until your coordinates are configured.
* **New Requests**: Swipe horizontally through incoming `Pending` bookings to inspect student/session details and tap **Accept** or **Reject** (rejecting automatically refunds the parent).
* **Today Session Schedule**: Timeline of your confirmed sessions for the day, with quick **Chat** buttons and tap-to-open **Session Details**.

### 4.3 Public Profile & Home-Based Settings (`My Trainer Dashboard`)
Go to **Profile** > **My Trainer Dashboard** > **Update Profile**:
* **Location (City/Area)**: Enter your area name and **tap the map button** to pick your exact service base coordinates on Google Maps.
* **About You (Bio)** & **Sports You Teach**: Keep your public description and sports list up to date.
* **Offer Home-based Sessions?**: Toggle ON if you are willing to travel to parents' homes, and set an optional **Travel Surcharge (Per Session)** in RM (**100% of this fee goes to you**).
* Tap **Save Profile**.

### 4.4 Availability & Operating Hours (`Schedule`)
On the **Schedule** (`Appointments`) tab:
* **Accepting Requests Toggle**: Switch OFF to pause incoming requests (**For 1 Hour**, **For 4 Hours**, **Until Tomorrow**, or **Until I turn it back on**). Timed pauses automatically resume when the period expires.
* **Weekly Calendar & Timeline**: Tap any day in the week strip to view **Action Req.** (Pending), **Confirmed** (Accepted), and **Completed** appointments.
* **Operating Hours (Clock FAB)**: Tap the floating clock button at the bottom right to toggle open days vs **Rest Day** for each day of the week (Monday–Sunday), then tap **Save Changes**.

### 4.5 Managing Students & Completing Sessions (`Students` & `Session Details`)
* **My Students (`Students`)**: View student counts (**Total Students**, **Active Sessions**, **Pending Requests**) and filter cards across **Active**, **Pending**, and **Past** tabs. Cards display special needs tags, **Message Parent**, and action buttons (**Accept Request**, **Review New Request**, **View Performance**, or **View History**).
* **Completing a Session & Logging Feedback**:
  1. Once an `Accepted` session's scheduled end time has passed, open **Session Details** and tap **Mark as Completed**.
  2. In the **Session Feedback** sheet, rate **Focus & Attention** (1–5), **Energy Level** (1–5), and enter mandatory **Trainer Remarks**.
  3. Tap **Submit & Complete**.
  4. The parent is notified of the new progress report, and your net earnings (after platform commission: **20%** standard rate, or **10%** Master Coach rate once you reach **30+ completed sessions**, plus **100%** of any travel fee) are added to your wallet.

### 4.6 Continuous Learning & CPD Badges (`Academy`)
Approved trainers can access:
* **My Badges**: Tracks your total CPD points and displays 7 milestone badges:
  * `Certified Pro` (50 pts)
  * `First Aid Hero` (100 pts)
  * `Autism Expert` (200 pts)
  * `Sign Lang Basic` (300 pts)
  * `Sensory Play` (450 pts)
  * `Child Psych` (600 pts)
  * `Master Coach` (1000 pts)
* **Advanced Courses**: Browse advanced articles, videos, and quizzes showing `+ X CPD Points`. After completing a quiz, an administrator verifies and awards your CPD points.

### 4.7 Trainer Wallet & Withdrawals (`My Wallet`)
Go to **Profile** > **Wallet**:
* View your **Available Balance** (RM) and **Recent Transactions** (pull down to refresh).
* Tap **Withdraw Funds**:
  1. If you have not saved payout details yet, complete the **Add Bank Details** sheet (**Bank Name**, **Account Number**, **Account Holder Name**) and tap **Save Details**.
  2. Tap **Withdraw Funds** again, enter an amount within your available balance, and tap **Submit Request**.
  3. Your balance is deducted immediately and a `Pending` withdrawal record is created until the administrator completes the bank transfer and approves the request.

---

## 5. Common Features (Chat, AI Assistant, Support & Settings)

### 5.1 Real-Time Chat & AI Assistant (`Chats`)
* Tap the chat bubble icon on the Home screen to open **Chats** (search conversations by name).
* **AI Assistant**: Pinned at the top of the chat list. Powered by Google Gemini, it answers questions about how to use the app and offers general sports therapy guidance for children with autism.
* **1-on-1 Chat**: Exchange real-time text messages and share photos via the attachment icon (**Take a Photo** or **Choose from Gallery**). Tap any sent image to view and zoom in full screen.

### 5.2 Help & Support Tickets (`Contact us`)
Go to **Profile** > **Contact us**:
* Tap **New Ticket**, select a category (**Billing & Payment**, **Appointment / Reschedule**, **Technical Issue**, **Trainer Feedback**, or **Other**), describe your issue, and tap **Submit Ticket**.
* Tap any ticket to chat with the support team in real time.
* **Escalating a Ticket**: If a ticket is marked `RESOLVED` but the issue persists, tap the orange **`!`** (**Escalate Issue**) icon in the top-right corner of the ticket chat to reopen and escalate it to senior management.

### 5.3 Language & Log Out
* **Language**: Go to **Profile** > **Language** to switch instantaneously between **English** and **中文**.
* **Log Out**: Go to **Profile** > **Log Out** and confirm to sign out safely.

---

## 6. Admin Web Panel Guide

Administrators log in on the web interface to access the 8-section sidebar (**AdminSideMenu**):

1. **Dashboard**: View KPI cards (**Total Users**, **Total GMV**, **Net Profit**), a **User Distribution** pie chart (Parents / Trainers / Admins), and a **GMV Trend (Last 6 Months)** bar chart.
2. **Verification**: Switch between **Pending**, **Approved**, and **Rejected** tabs. Click **Review Document** to inspect applicant bios and uploaded certificates, verify Google Form quiz completion, and either **Approve Trainer** or **Reject** (with a mandatory rejection reason). Both actions send push notifications to the applicant.
3. **Appointments**: Monitor all platform bookings across **All**, **Pending**, **Accepted**, **Completed**, **Cancelled**, and **Rejected** filters. Use the gavel (**Force Intervention**) button on active/pending appointments to forcibly cancel a session, trigger automated refunds, and notify both parties.
4. **Transactions**: Review **Total Revenue (RM)**, **Total Sessions Booked**, and **Refunded Count**, and filter by transaction type (`topUp`, `payment`, `deduct`, `refund`, `earning`, `withdrawal`). For `Pending` trainer withdrawals, click **APPROVE** to view the trainer's bank details, perform the manual bank transfer, and confirm approval.
5. **Users**: Monitor **Total Parents**, **Active Trainers**, and **Suspended Accounts**. Filter by role (`parent`, `trainer`, `admin`) and click **Suspend** or **Activate** to manage account access.
6. **Content**: Manage **Parent Resources** and **Trainer Assessments**:
   * Toggle visibility (`PUBLISHED` / `DRAFT`) using the eye icon.
   * Click **Create New** to publish articles, videos, or quizzes with external URLs, onboarding vs. advanced flags, and CPD point values.
   * Click **Grant CPD** to award CPD points to a trainer by email after verifying quiz completion (automatically unlocking milestone badges).
7. **Support**: View incoming user tickets in a split-pane inbox (showing an **Action Required** counter), reply in real time, and click **Mark as Resolved** once completed.
8. **Fees**: Configure global platform parameters and click **Save Changes**:
   * **SLA Cancellation Policy**: Cancellation Penalty (`%`, default `30%`) and Travel Penalty Threshold (`Hours`, default `4`).
   * **Coach Commission Rate**: Standard Take Rate (`%`, default `20%`), Master Coach Take Rate (`%`, default `10%`), and Master Coach Threshold (`Sessions`, default `30`).
   * **Domain Base Fees**: Base Hourly Rate (`RM`, default `80.00`) and Remote Session Discount (`- RM`, default `10.00`).