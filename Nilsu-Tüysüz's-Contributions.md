## Personal Information
- **Name**: Nilsu Tüysüz
- **Student ID**: 2022400276
- **Group Number**: 3

---

## Tasks & Contributions

### 1. First weeks and Team work
- Created/updated bio page: [Link](https://github.com/bounswe/bounswe2025group3/wiki/Nilsu's-Bio)
- Created the page about advantages of Git [Link](https://github.com/bounswe/bounswe2025group3/wiki/Advantages-of-Git)
- Created new labels such as brainstorm
- Created the user scenarios #13 and #14
- Created a version of the Use-Case Diagram [Related Issue](https://github.com/bounswe/bounswe2025group3/issues/36)
- Created template for scenarios according to feedback from the Assistant.
- Assigned the scenarios to every team members and reviewed all and completed all the undone mockups.
- Assigned the sequence diagrams to all teams and reviewed most.
- Revised class-diagrams,UML diagrams.
- Created a pull request template.[PR Template](https://github.com/bounswe/bounswe2025group3/issues/144)
---

### 2. Meeting Participation & Project Decision
- Attended meetings: Attended to every meeting except [Meeting #5 and Meeting #9 ]
- Contributed to decision-making on every one of them.

---

### 3. Requirements Engineering
- Participated in brainstorming.
- Reviewed requirements and questions.[Revision Link](https://github.com/bounswe/bounswe2025group3/issues/27)
- Refined requirements according to Elicitation Questions meeting.

---

### 4. Modeling and Design
- Created Sequence Diagrams: [Related Issue](https://github.com/bounswe/bounswe2025group3/issues/39) , [Related Diagrams](https://github.com/bounswe/bounswe2025group3/wiki/Rewards,Badges-and-Leaderboard-System-Sequence-Diagrams)
- Reviewed diagrams.

---

### 5. Technical Research and Team Structure
- Joined subteam Backend.
- Researched technologies : Django REST Framework (Python 3.9+),
Spring Boot (Java 17+),
Database Systems,
MySQL 8.0+,
PostgreSQL 14.0+

---

### 6. Development Contributions

#### Frontend Contributions:
- Enhanced WikiData External API, fetching definition of Waste Management but wasn't merged at the time of the deployment/presentation.

[Infobox regarding the Definition of "Waste Management" using External API](https://github.com/bounswe/bounswe2025group3/issues/153), 

[Link](https://github.com/bounswe/bounswe2025group3/blob/infobox_nilsu/practice-app/frontend-web/src/services/wikidata.js)

<img width="762" alt="Ekran Resmi 2025-05-17 16 00 49" src="https://github.com/user-attachments/assets/117f3188-d76a-4f7a-9823-8ccf13fef851" />




#### Backend Contributions:
- Collaborated with Emin and other members on the development.
- Was in charge of Recommendations and Tips features under Community branch. However it wasn't merged because the frontend wasn't ready yet. [Related Branch](https://github.com/bounswe/bounswe2025group3/tree/feature/community/practice-app/backend)

- Still had a PR regarding the feature [PR #143](https://github.com/bounswe/bounswe2025group3/pull/143)
- Executed unit tests on waste. [Test on waste](https://github.com/bounswe/bounswe2025group3/issues/149)
`
class TestTotalWasteCalculation:
    
    def test_total_waste_calculation_for_user(self):
        """Test that the total waste quantity for a user is calculated correctly."""
        user = UserFactory()
        subcategory1 = SubCategoryFactory()
        subcategory2 = SubCategoryFactory()

        # Create waste logs for the user
        WasteLogFactory(user=user, sub_category=subcategory1, quantity=2.5)
        WasteLogFactory(user=user, sub_category=subcategory1, quantity=3.0)
        WasteLogFactory(user=user, sub_category=subcategory2, quantity=1.5)

        # Calculate total waste quantity
        total_waste = WasteLog.objects.filter(user=user).aggregate(total_quantity=sum([log.quantity for log in WasteLog.objects.filter(user=user)]))["total_quantity"]

        # Expected total is 2.5 + 3.0 + 1.5 = 7.0
        assert total_waste == 7.0`
- Tested the Recommendations/Community features using Pytest, Django Rest Framework’s built-in testing tools, Swagger for API testing, and Postman to ensure endpoint reliability.
- Also tested Login ,Sign up and waste log using Swagger.
- Also collaborated with Emin on enabling Google authentication using Google Cloud console to retrieve OAuth credentials (e.g., client_id, client_secret).[Related issue](https://github.com/bounswe/bounswe2025group3/issues/80)

---