# Summary of Fall Semester 2024

### Documents
[Onboarding Material](https://github.com/umple/AcademicTeamManagement/wiki/Onboarding) Necessary material to know when working on this project.

[UI Improvements](https://github.com/umple/AcademicTeamManagement/wiki/UI-Improvements) Documented ui prototypes showed to customer.

[Testing Guide](https://github.com/umple/AcademicTeamManagement/wiki/Testing-Guide) Comprehensive guide for testing.

[Meeting Notes](https://github.com/umple/AcademicTeamManagement/wiki/Client-Meetings) Meeting notes with client.

[First Semester Summary](https://github.com/umple/AcademicTeamManagement/wiki/First-Semester-Summary) Work done in the previous semester can be found here.

README files have been added to folders where the client needed clarification when we did a final code review. Comments were added at critical points in the code.


## Meeting Minutes

<b style="font-weight:normal;" id="docs-internal-guid-554896c0-7fff-036d-1163-b6340423e9db"><div dir="ltr" style="margin-left:0pt;" align="left">
  | Client | TA
-- | -- | --
Meeting Minutes | 180 ~ 20 mins/meeting | 15 ~ 15 mins/meeting
Final Code Review | 180 mins | --

</div><br /></b>

## Table of Contributions
<html><head></head><body>

Name | Contributions | Hours Worked
-- | -- | --
Ella | - Started step-by-step run guide  - Added redirects for role-based pages  - Completed onboarding document  - Fixed app crashing issue - Started refining database schema | 120 hours
Fatemeh | - Updated professor homepage  - Added tooltips for user guidance  - Navbar and homepage updates for different user roles  - Enhanced group list refresh functionality  - Fixed inconsistencies in group/student data  - Bulk action functionality | 120 hours
Tiana | - Made group and project info visible for students  - Improved GitHub Actions, added artifacts, and developed student group info on the homepage  - Marked outdated wiki pages  - Completed onboarding document - Second Semester Summary | 120 hours
All | - Reviewed critical code sections | -


<p>Each member contributed an estimated <strong>120 hours</strong> to the project, totaling approximately <strong>360 hours</strong> of effort collectively.</p></body></html>


</div></b>

## Summary of Issues Considered and Resolved

<hr>
<h3>Challenges Encountered and Solutions</h3>
<ol>
<li>
<p><strong>Role Mismatch for Garzon (Nov 20):</strong></p>
<ul>
<li><strong>Problem:</strong> Garzon was unable to log in due to incorrect role setup.</li>
<li><strong>Solution:</strong> Profile updated in the professor table. Redirects were implemented to resolve role-based navigation issues.</li>
</ul>
</li>
<li>
<p><strong>Bugs in Group Management (Oct 23):</strong></p>
<ul>
<li><strong>Problem:</strong> Inconsistencies in student data and group management functionality.</li>
<li><strong>Solution:</strong> Enhanced group refresh logic and added tooltips for better usability.</li>
</ul>
</li>
<li>
<p><strong>Database Cleanup and Refactoring (Sep - Nov):</strong></p>
<ul>
<li><strong>Problem:</strong> Outdated database schema and APIs causing inefficiencies.</li>
<li><strong>Solution:</strong> Refactored APIs, created a realistic test database, and removed redundant code.</li>
</ul>
</li>
<li>
<p><strong>Code Freeze Preparation (Nov 6):</strong></p>
<ul>
<li><strong>Problem:</strong> Ensuring stability before the release.</li>
<li><strong>Solution:</strong> Comprehensive bug fixes and enhanced documentation for smooth maintenance.</li>
</ul>
</li>
</ol>
<hr>
<h3>Updates from the Original Proposal</h3>
<ul>
<li>
<p><strong>Expanded Scope:</strong></p>
<ul>
<li>Redirect feature added for role-based navigation issues.</li>
<li>Comprehensive onboarding kit introduced, including frontend architecture, API details, and database structure.</li>
</ul>
</li>
<li>
<p><strong>Additional Features:</strong></p>
<ul>
<li>Improved tooltips for better user guidance.</li>
<li>Enhanced UI/UX for group management and section creation.</li>
</ul>
</li>
</div></b>

## Future Work
* Complete [database refactoring](https://github.com/umple/AcademicTeamManagement/tree/databaseRehab). With the time that we had, we were unfortunately unable to complete a database refactoring. 
* Add more test cases. Local tests were done and can found in these branches [component-tests](https://github.com/umple/AcademicTeamManagement/tree/component-tests) and [backend-tests](https://github.com/umple/AcademicTeamManagement/tree/backend-tests).
* Continue fixing [issues](https://github.com/umple/AcademicTeamManagement/issues).

### Final Achievements

Our team successfully developed the **Academic Team Management** application, delivering the following key functionalities:  

- **Student Management**: Enabled professors and administrators to import student lists, manage groups, and handle project assignments seamlessly.  
- **Role-Based Access**: Improved the user experience with role-specific dashboards, navigation, and redirects.  
- **Enhanced Usability**: Added tooltips, visual indicators, and auto-refreshing lists for better navigation and interactivity.  
- **Data Integrity**: Addressed inconsistencies in group and student data, ensuring accurate records and streamlined operations.  
- **Comprehensive Documentation**: Delivered a detailed onboarding guide, updated the wiki, and provided clear instructions for future maintainers.  
- **Automation and Testing**: Implemented GitHub Actions for automated testing, and created robust unit and end-to-end test suites for quality assurance.  

### Deployment and Handover Plans

To ensure a smooth deployment and transition:  

1. **Deployment**:
   - The application will be hosted on Docker, with all services (frontend, backend, and database) running in isolated containers.
   - Final testing has been completed on local environments.
   - Deployment scripts are included in the repository for easy setup by new users.  

2. **Handover**:
   - **Documentation**: All necessary information is available in the wiki, including architecture details, a step-by-step run guide, and troubleshooting FAQs.  
   - **Code Comments**: Critical parts of the code have been annotated to explain their purpose and logic.  
   - **Support Period**: Our team will be available for the next month to assist with any urgent issues or queries.  

3. **Future Maintenance**:
   - Suggestions for regular database backups and periodic code reviews have been documented.
   - A list of known [issues and feature enhancement](https://github.com/umple/AcademicTeamManagement/issues) ideas has been handed over to the professor.

### Lessons Learned

Throughout the project, our team gained valuable insights and overcame several challenges:  

- **Team Coordination**: Balancing individual contributions with collaborative efforts taught us the importance of regular communication. 
- **Adaptability**: Addressing unexpected issues, such as login role mismatches and Chrome prompt bugs, improved our problem-solving skills.  
- **User-Centered Design**: Incorporating feedback from the professor and focusing on usability helped us create a more intuitive and functional application.  
- **Documentation Discipline**: Maintaining up-to-date documentation during the project ensured a smoother handover and better knowledge transfer.  
- **Technical Growth**: Working with technologies like React, Flask, MongoDB, Docker, and GitHub Actions deepened our understanding of modern development practices.  



