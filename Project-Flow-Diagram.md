#  1. Team and Title Details

**Project Title:** Student Portal

**Team Member Name:**

1. Akib Mahmud Pious (2254901021)
2. Md. Tahsinul Islam (2254901057)
3. Md. Shairzil Mia (2254901059)
4. Azmain Faik (2254901081)
5. Md. Fardin Islam (2254901087)
6. Md. Rasheduzzaman Imran (2254901113)

# 2. Overview of the project

Students often face difficulties in managing the academic resources and tracking their progress. This portal simplifies the process by combining academic performance stats, schedules, bill payment system, campus life support and learning materials into a single, user-friendly application. The application is designed for mobile platforms, ensuring accessibility for both Android and iOS. The app follows a clean, modern, and minimalistic UI design, with straightforward navigation, card-based layouts, and clear categorization for resources. Charts and graphs are used to visualize academic performance, while a calendar interface displays schedules and events. The portal uses minimal system sounds (such as gentle notification tones for reminders, deadlines, or successful downloads).

# 3. Project flow screens and flow

<img src="Resources/images/User Interface/project_flow.jpg" width="500"/>

# 4. User Interface

## Admin Approval

<img src="Resources/images/User Interface/admin_approval.jpg" width="500"/>

## Campus Maintenance Request

<img src="Resources/images/User Interface/create_request.jpg" width="500"/>
<img src="Resources/images/User Interface/my_request.jpg" width="500"/>

## Academic Dashboard

<img src="Resources/images/User Interface/Academic Dashboard.jpg" width="500"/>

## Student Profile

<img src="Resources/images/User Interface/Student profile.jpg" width="500"/>

[[Resources/images/User Interface/Bill and Payment.jpeg]] 
[[Resources/images/User Interface/Course Evaluation.jpeg]]

## My Library Resources

[[Resources/images/User Interface/MyLibRes.jpg]]

# 5. Usage  

## Student Coursekit  

### 1. Access Course Resources  
- **Action**: Student selects a course from **Coursekit**.  
- **System**: Retrieves list of uploaded resources (slides, notes, books, past papers).  
- **Result**: Displays resources with course description.  
- **Feedback**:  
  - Success → Resource list shown  
  - Failure → `No resources available yet`  

### 2. Preview & Download  
- **Action**: Student clicks on a resource.  
- **System**: Opens file preview and provides download option.  
- **Result**: File is displayed or downloaded.  
- **Feedback**:  
  - Success → `Download successful`  
  - Failure → `Download failed. Please try again`  

### 3. Resource Filtering  
- **Action**: Student applies filter (slides, notes, books, past questions).  
- **System**: Displays only selected type of resources.  
- **Result**: Faster navigation.  

## Student Profile  

### 1. Access Profile  
- **Action**: Student logs in.  
- **System**: Fetches personal and academic profile.  
- **Result**: Profile is displayed with editable fields.  
- **Feedback**: If corrupted → `Profile data not available`  

### 2. Edit Profile  
- **Action**: Student updates personal or academic details.  
- **System**: Validates mandatory fields before saving.  
- **Result**: Updated information is stored and shown immediately.  
- **Feedback**:  
  - Success → `Profile updated successfully`  
  - Failure → `Please fill all required fields` 

## Academic Dashboard  

### 1. View Academic Performance  
- **Action**: Student logs into **Dashboard**.  
- **System**: Loads GPA, CGPA, semester results, and attendance data.  
- **Result**: Displays overall performance statistics.  
- **Feedback**:  
  - Success → GPA/CGPA shown with graphs/stats  
  - Failure → `Performance data not available`  

### 2. Semester Details  
- **Action**: Student selects a semester.  
- **System**: Retrieves course-wise grades and attendance.  
- **Result**: Detailed performance displayed.  
- **Feedback**: Missing data → `Calculation error`  

### 3. Class Schedule & Calendar  
- **Action**: Student opens schedule/calendar tab.  
- **System**: Shows timetable and university calendar with events (exams, deadlines, holidays).  
- **Result**: Events appear with filter options (exam, assignment, holiday).  
- **Feedback**:  
  - Success → Calendar loaded  
  - Failure → `No schedule available yet` / `Calendar unavailable at this time`  

### 4. Notifications & Reminders  
- **Action**: System checks upcoming events.  
- **System**: Sends reminders for classes, deadlines, exams.  
- **Result**: Student stays updated.  
- **Feedback**: If error → User prompted to check manually.  

## My Library Resources

### 1. User Login / Access

- **Action**: Student logs in with their account.  
- **System**: Verifies credentials and fetches student profile.  
- **Result**: Grants access to `My Library Resources` dashboard.  
- **Feedback**:  
  - Success → Welcome screen  
  - Failure → Error message (“Invalid ID or password”)  

### 2. View Borrowed Books

- **Action**: Student clicks on `My Library Resources`.  
- **System**: Retrieves a list of borrowed books from the database.  
- **Result**: Displays books with details:  
  - Title  
  - Author  
  - Issue date  
  - Return deadline  
- **Feedback**:  
  - If books exist → Show list  
  - If no books → Show “No borrowed books”  
  - If error → Show error message + retry option  

### 3. Due Date & Overdue Highlight

- **Action**: System checks book return dates.  
- **System**:  
  - Marks overdue books in **red**  
  - Shows “due soon” notification for items close to deadline  
- **Result**: Student is visually alerted to avoid fines.  
- **Feedback**: Optional email/SMS reminders  

### 4. Legal Checkout / Return

- **Action**: Student returns a book at the library counter.  
- **System**: Updates record → Removes book from borrowed list.  
- **Result**: Dashboard updates instantly.  
- **Rule**: If overdue, late fee is calculated.  
- **Feedback**:  
  - Success → “Book returned successfully”  
  - Overdue → “Late fee applied”  

## Lost and Found Board

### 1. Access Board

- **Action**: Student opens **Lost and Found Board**.  
- **System**: Loads all posted items (lost + found).  
- **Result**: List is displayed with filters (by date, type).  
- **Feedback**: Error message if records fail to load.  

### 2. Post Lost Item

- **Action**: Student clicks `Report Lost Item`, fills in:  
  - Item name  
  - Description  
  - Location  
  - Date  
  - Contact info (optional)  
- **System**: Validates required fields.  
- **Result**: Saves entry in database and posts it to board.  
- **Feedback**:  
  - Success → “Item posted successfully”  
  - Failure → “Please fill all required fields” or “Failed to save, try again”  

### 3. Post Found Item

- **Action**: Student clicks **Report Found Item**, enters details.  
- **System**: Validates input.  
- **Result**: Posts item under “Found” category.  
- **Rule**: May require admin approval to prevent misuse.  

### 4. Browse & Claim

- **Action**: Students search or filter items.  
- **System**: Returns matching results.  
- **Result**: Student identifies possible match.  
- **Rule**: Claiming may require verification (e.g., ID card, description match).  
- **Feedback**:  
  - Success → “Item claim submitted”  
  - Failure → “Claim could not be verified”  

## Campus Maintenance Request  

### 1. Submit Request  
- **Action**: Student/faculty opens **Maintenance Request Form** and fills in details (location, description, image).  
- **System**: Validates required fields, checks for duplicates, verifies file format.  
- **Result**: If valid, a unique Request ID is generated, and request is sent to administrators.  
- **Feedback**:  
  - Success → `Request submitted successfully`  
  - Missing fields → `Please fill out all required fields`  
  - Invalid/duplicate → Rejected or merged request notification  
  - Unsupported image → Upload blocked until corrected  

### 2. Request Processing  
- **Action**: Administrator reviews request.  
- **System**: Approves valid requests, forwards them to the maintenance department.  
- **Result**: Request moves to **Acknowledged → Assigned → In Progress → Resolved** status flow.  
- **Feedback**: Students/faculty receive notifications at each status update.  

### 3. Duplicate Linking  
- **Action**: Multiple users report the same issue.  
- **System**: Links them under one ticket.  
- **Result**: Prevents duplicate requests.  
- **Feedback**: Users informed that their report is already recorded.  

# 6. Assets

User Interface and Project Flow Diagram images are needed for now.
