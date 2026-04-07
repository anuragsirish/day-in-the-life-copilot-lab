---
title: "PRD: Add Course Prerequisites"
branch: feature/add-course-prerequisites
related_issues: "#1"
status: draft
created: 2026-04-07
---

# PRD: Add Course Prerequisites

## 1. Feature Overview

Enable administrators to define prerequisite relationships between courses, allow students to view required prerequisites on course detail pages, and enforce prerequisite completion during enrollment validation.

**Related Issues:** [#1 — [Feature]: Add Course Prerequisites](https://github.com/anuragsirish/day-in-the-life-copilot-lab/issues/1)

---

## 2. User Stories

1. **As an administrator**, I want to add one or more prerequisite courses to any course via the course edit page, so that students are required to meet academic prerequisites before enrolling.

2. **As a student**, I want to see the list of prerequisite courses on the course detail page (with links), so that I know which courses I must complete before I can enroll.

3. **As the enrollment system**, I want to validate that a student has a passing grade (A–D) in all prerequisite courses before allowing a new enrollment, so that academic standards are maintained automatically.

---

## 3. Acceptance Criteria

### Story 1 — Admin manages prerequisites
- [ ] Course Edit page (`/Courses/Edit/{id}`) shows a multi-select list of all other courses as potential prerequisites.
- [ ] Saving the form persists the selected prerequisites to the database.
- [ ] The system prevents circular prerequisite chains (e.g., Course A → B → A) and returns a validation error.
- [ ] Removing all prerequisites from a course saves correctly (no orphan rows).

### Story 2 — Student views prerequisites
- [ ] Course Details page (`/Courses/Details/{id}`) displays a "Prerequisites" section.
- [ ] Each prerequisite is shown as a link to its own detail page.
- [ ] If a course has no prerequisites, the section shows "None".

### Story 3 — Enrollment validation
- [ ] `EnrollmentsController` (or enrollment service) checks prerequisites before creating an enrollment.
- [ ] If one or more prerequisites are not satisfied, enrollment is rejected with a descriptive error message listing the missing courses.
- [ ] Courses with no prerequisites allow unrestricted enrollment (no regression).

---

## 4. Technical Considerations

### Affected Projects

| Project | Changes |
|---|---|
| `ContosoUniversity.Core` | New `CoursePrerequisite` join entity; update `Course` model |
| `ContosoUniversity.Infrastructure` | Update `SchoolContext` (new `DbSet`, Fluent API config); add EF Core migration |
| `ContosoUniversity.Web` | Update `CoursesController`, `CourseViewModel`; update Edit/Details Razor views; update enrollment logic |
| `ContosoUniversity.Tests` | Unit + integration tests for prerequisite validation |
| `ContosoUniversity.PlaywrightTests` | E2E tests for admin edit and student detail flows |

### Domain Model Changes

Add a self-referencing many-to-many join entity to `ContosoUniversity.Core/Models/`:

```csharp
// ContosoUniversity.Core/Models/CoursePrerequisite.cs
public class CoursePrerequisite
{
    public int CourseID { get; init; }           // The course that has the prerequisite
    public int PrerequisiteCourseID { get; init; } // The required prerequisite course
    public virtual Course Course { get; init; } = null!;
    public virtual Course Prerequisite { get; init; } = null!;
}
```

Update `Course.cs` to add navigation collections:

```csharp
public virtual ICollection<CoursePrerequisite> Prerequisites { get; set; } = new List<CoursePrerequisite>();
public virtual ICollection<CoursePrerequisite> RequiredBy { get; set; } = new List<CoursePrerequisite>();
```

### Database Changes

- New table: `CoursePrerequisite` with composite PK (`CourseID`, `PrerequisiteCourseID`), two FKs to `Course`.
- EF Core migration required (update `SchoolContext` with `DbSet<CoursePrerequisite>` and Fluent API configuration).

### API / Controller Changes

- **`CoursesController.Edit` (GET/POST):** Load available courses for prerequisite selection; save/update `CoursePrerequisite` rows; validate no circular dependency before saving.
- **Enrollment logic** (in `EnrollmentsController` or a dedicated `IEnrollmentValidationService`): Query completed enrollments (Grade A–D) and compare against the course's prerequisites before allowing a new `Enrollment` to be created.

### Views and UI

- `Views/Courses/Edit.cshtml`: Add a checked-list or multi-select for prerequisite courses (pattern similar to existing `AssignedCourseData` multi-select used for instructor course assignments).
- `Views/Courses/Details.cshtml`: Add a "Prerequisites" section below course metadata.

---

## 5. Testing Requirements

### Unit Tests (`ContosoUniversity.Tests`)
- `CoursePrerequisiteValidator_CircularDependency_ThrowsValidationException()`
- `EnrollmentService_PrerequisiteNotMet_BlocksEnrollment()`
- `EnrollmentService_PrerequisiteSatisfied_AllowsEnrollment()`
- `EnrollmentService_NoCoursePrerequisites_AllowsEnrollmentUnrestricted()`

### Integration Tests (`ContosoUniversity.Tests` with `WebApplicationFactory`)
- POST to `Courses/Edit/{id}` with prerequisite selection saves rows correctly.
- POST to `Courses/Edit/{id}` with a circular prerequisite returns a model validation error.
- POST to enroll a student missing prerequisites returns HTTP 400/422 with error detail.

### E2E Tests (`ContosoUniversity.PlaywrightTests`)
- Admin can open Course Edit page, select prerequisites, save, and see them reflected on Course Details.
- Student visits Course Details and sees prerequisite list with working links.
- Enrollment attempt without prerequisites shows a clear error message.

---

## 6. Out of Scope

- Prerequisite depth limits (e.g., max chain length) — not enforced in v1.
- Student-facing "prerequisite completion progress" dashboards.
- Automatic prerequisite suggestions or AI-driven recommendations.
- Grade threshold configuration (passing grade fixed at A–D / non-null).

---

## 7. Dependencies

- Existing `Enrollment` model must have a non-null `Grade` to indicate course completion — already supported via `Grade? Grade` (null = in-progress or not graded).
- `IRepository<T>` generic repository pattern used in `CoursesController` must support eager loading of the new `Prerequisites` navigation property (via `Include` / `GetQueryable()`).
- Admin role authorization (`[Authorize(Roles = "Admin")]`) already applied to Course Edit — no changes needed for access control.
