### 1. Team and Title Details

Team Member Name:

1. Akib Mahmud Pious(2254901021)
2. Md.Tahsin Islam(2254901057)
3. Md.Shairzil Mia(2254901059)
4. Azmain Faik(2254901081)
5. Md.Fardin Islam(2254901083)
6. Md.Rasheduzzaman Imran(2254901113)

### 2. Overview of the project.

**Story:** 

Students often face difficulties in managing the academic resources and tracking their progress. This portal simplifies the process by combining academic performance stats, schedules, bill payment system, campus life support and learning materials into a single, user-friendly application.



**Target Platform:** 

The application is designed for mobile platforms, ensuring accessibility for both Android and iOS.



**Visual Style:** 

The app follows a clean, modern, and minimalistic UI design, with straightforward navigation, card-based layouts, and clear categorization for resources. Charts and graphs are used to visualize academic performance, while a calendar interface displays schedules and events.



**Audio Style:**

The portal uses minimal system sounds (such as gentle notification tones for reminders, deadlines, or successful downloads).

### 3. Project flow screens and flow.

<img src="Resources/images/User Interface/project_flow.jpg" width="500"/>

### 4. User Interface

**Admin Approval**

<img src="Resources/images/User Interface/admin_approval.jpg" width="500"/>

**Campus Maintenance Request**

<img src="Resources/images/User Interface/create_request.jpg" width="500"/>
<img src="Resources/images/User Interface/my_request.jpg" width="500"/>


[[Resources/images/User Interface/Bill and Payment.jpeg]] 
[[Resources/images/User Interface/Course Evaluation.jpeg]]

[[Resources/images/User Interface/MyLibRes.jpg]]

### 5. Usage

# Project Mechanics and Flows

---

## My Library Resources

### 1. User Login / Access
- **Action**: Student logs in with their account.  
- **System**: Verifies credentials and fetches student profile.  
- **Result**: Grants access to “My Library Resources” dashboard.  
- **Feedback**:  
  - Success → Welcome screen  
  - Failure → Error message (“Invalid ID or password”)  

### 2. View Borrowed Books
- **Action**: Student clicks on **My Library Resources**.  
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

---

## Lost and Found Board

### 1. Access Board
- **Action**: Student opens **Lost and Found Board**.  
- **System**: Loads all posted items (lost + found).  
- **Result**: List is displayed with filters (by date, type).  
- **Feedback**: Error message if records fail to load.  

### 2. Post Lost Item
- **Action**: Student clicks **Report Lost Item**, fills in:  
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

---


### 6. Assets:

List what assets are needed. This includes images and sounds. There is no need for actual images, just a clear list of what is needed.

