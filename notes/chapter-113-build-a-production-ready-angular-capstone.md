# Chapter 113 - Build and Ship an Angular Capstone

This chapter combines Angular skills into a small course planner. The app lists courses, filters them, opens a detail view, and saves a user's selected course. The goal is not to build a large product in one file. It is to practice clear components, typed data, routing, forms, accessibility, tests, and production checks as connected parts.

## Define the app before coding

The course planner needs:

- A course list with title, level, and duration.
- A text search and level filter.
- A route that shows one course by ID.
- A form to save a learner's display name and selected course.
- A clear empty state, loading state, and error state.
- Tests for filtering and form validation.

Keep the first version local and deterministic. Add a server only when the app needs persistence across devices or users.

## Define typed course data

```ts
export interface Course {
  id: string;
  title: string;
  level: 'beginner' | 'intermediate';
  durationHours: number;
}

export const COURSES: Course[] = [
  { id: 'ng-start', title: 'Angular Foundations', level: 'beginner', durationHours: 5 },
  { id: 'ng-forms', title: 'Practical Angular Forms', level: 'intermediate', durationHours: 4 },
  { id: 'ng-routing', title: 'Routes and Navigation', level: 'beginner', durationHours: 3 }
];
```

Use a union type for the known level values so invalid levels are caught while coding. If this data comes from an API, validate it at runtime too. A TypeScript interface does not validate network data.

## Build a searchable list

```ts
import { Component, computed, signal } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { RouterLink } from '@angular/router';
import { COURSES } from './course-data';

@Component({
  selector: 'app-course-list',
  standalone: true,
  imports: [FormsModule, RouterLink],
  template: `
    <h1>Course planner</h1>

    <label for="course-search">Search courses</label>
    <input id="course-search" [(ngModel)]="searchText" />

    <label for="level-filter">Level</label>
    <select id="level-filter" [(ngModel)]="selectedLevel">
      <option value="all">All levels</option>
      <option value="beginner">Beginner</option>
      <option value="intermediate">Intermediate</option>
    </select>

    @if (filteredCourses().length > 0) {
      <ul>
        @for (course of filteredCourses(); track course.id) {
          <li>
            <a [routerLink]="['/courses', course.id]">{{ course.title }}</a>
            <span>{{ course.level }} - {{ course.durationHours }} hours</span>
          </li>
        }
      </ul>
    } @else {
      <p role="status">No courses match these filters.</p>
    }
  `
})
export class CourseListComponent {
  readonly courses = COURSES;
  searchText = '';
  selectedLevel: 'all' | Course['level'] = 'all';

  filteredCourses = computed(() => {
    const query = this.searchText.trim().toLocaleLowerCase();
    return this.courses.filter(course => {
      const matchesText = course.title.toLocaleLowerCase().includes(query);
      const matchesLevel = this.selectedLevel === 'all' || course.level === this.selectedLevel;
      return matchesText && matchesLevel;
    });
  });
}
```

For a current Angular application using signals for form state, use a signal-based form model or update computed dependencies appropriately. The illustrative `ngModel` example demonstrates the template-driven form option; an ordinary class string is not a signal, so a `computed` function will not automatically recalculate when that string changes. A correct signal-based version is:

```ts
searchText = signal('');
selectedLevel = signal<'all' | Course['level']>('all');

filteredCourses = computed(() => {
  const query = this.searchText().trim().toLocaleLowerCase();
  const level = this.selectedLevel();
  return this.courses.filter(course =>
    course.title.toLocaleLowerCase().includes(query)
    && (level === 'all' || course.level === level)
  );
});
```

Bind native input events to update these signals, or choose a reactive form and derive the visible list from form values. Keep the state model consistent. Do not mix ordinary fields with computed signals and expect automatic updates.

## Configure routes and detail lookup

```ts
import { Routes } from '@angular/router';
import { CourseListComponent } from './course-list.component';
import { CourseDetailComponent } from './course-detail.component';

export const routes: Routes = [
  { path: 'courses', component: CourseListComponent },
  { path: 'courses/:id', component: CourseDetailComponent },
  { path: '', pathMatch: 'full', redirectTo: 'courses' },
  { path: '**', redirectTo: 'courses' }
];
```

The detail component reads the route parameter and finds the course. Handle a missing ID explicitly:

```ts
const course = COURSES.find(item => item.id === this.route.snapshot.paramMap.get('id'));
if (!course) {
  this.notFound = true;
} else {
  this.course = course;
}
```

For data that changes while the component stays mounted, subscribe to or derive from route parameter changes instead of relying on a one-time snapshot.

## Add a validated enrollment form

```ts
import { FormControl, FormGroup, Validators } from '@angular/forms';

enrollmentForm = new FormGroup({
  displayName: new FormControl('', {
    nonNullable: true,
    validators: [Validators.required, Validators.minLength(2)]
  }),
  courseId: new FormControl('', {
    nonNullable: true,
    validators: [Validators.required]
  })
});

submit(): void {
  if (this.enrollmentForm.invalid) {
    this.enrollmentForm.markAllAsTouched();
    return;
  }

  const enrollment = this.enrollmentForm.getRawValue();
  this.statusMessage = `Enrollment ready for ${enrollment.displayName}.`;
}
```

Connect the form with `ReactiveFormsModule`, labels, and an error message associated with each control. The sample keeps the result in memory. A real enrollment endpoint must handle server validation and show a failure state if the request fails.

## Add useful tests

Test behavior from the user's perspective. For the filtering logic, verify a matching title and a level restriction. For the form, verify that missing fields prevent submission and valid fields allow it. Also test a route with an unknown course ID and the empty search result state.

Example pure filter helper:

```ts
function filterCourses(
  courses: Course[],
  query: string,
  level: 'all' | Course['level']
): Course[] {
  const normalizedQuery = query.trim().toLocaleLowerCase();
  return courses.filter(course =>
    course.title.toLocaleLowerCase().includes(normalizedQuery)
    && (level === 'all' || course.level === level)
  );
}
```

```ts
expect(filterCourses(COURSES, 'forms', 'all').map(course => course.id))
  .toEqual(['ng-forms']);

expect(filterCourses(COURSES, '', 'beginner').map(course => course.id))
  .toEqual(['ng-start', 'ng-routing']);
```

## Production checklist

- Build with the production configuration.
- Run unit tests and any configured end-to-end tests.
- Check keyboard navigation, labels, focus, and screen-reader status messages.
- Test narrow and wide viewports.
- Confirm deep links work on the production server.
- Confirm errors are useful and do not expose secrets.
- Review bundle output and remove unused dependencies.
- Verify environment-specific settings and deployment base paths.
- Confirm no tokens or private configuration are committed.

## Quick review

1. Why should API data be validated at runtime?
2. What should an empty search result show?
3. Why should a detail route handle an unknown ID?
4. What does `markAllAsTouched()` help accomplish?
5. Name three production checks beyond compiling the app.

### Answers

1. TypeScript types disappear at runtime, while API payloads can be malformed or outdated.
2. A clear message that no courses match, rather than a blank area.
3. A user can enter an invalid or stale URL, and the app needs a deliberate not-found state.
4. It makes validation feedback visible for controls the user has not interacted with yet.
5. Run tests, check accessibility and responsive layouts, test deep links, inspect bundle output, and review secrets and deployment settings.

## Exercises with solutions

### Exercise 1: Add a duration filter

Extend the filtering behavior to show courses shorter than six hours.

**Solution:** Add a predicate such as `course.durationHours < 6` to the filter condition. For a user-facing filter, model the selected maximum duration as form or signal state and test both boundary cases.

### Exercise 2: Fix stale computed state

The list uses `computed(() => this.searchText.trim())`, but `searchText` is an ordinary string changed by an input. Why might the displayed list not update?

**Solution:** Computed signals track signal reads, not arbitrary class field changes. Make the search value a signal and read `this.searchText()`, or use a form/value-change observable and derive the result from it.

### Exercise 3: Improve server failure behavior

The enrollment request fails, but the page still says “Enrollment complete.” What should change?

**Solution:** Show success only after the server confirms the enrollment. In the error branch, display a clear failure message, preserve the form values, and allow a deliberate retry.

## Coding challenge with solution

### Challenge: Implement a robust course filter

Write a pure function that filters by title substring, optional level, and maximum duration. A blank title query should match every title. Include solved example calls.

### Solution

```ts
type CourseLevel = 'beginner' | 'intermediate';

interface CourseRecord {
  id: string;
  title: string;
  level: CourseLevel;
  durationHours: number;
}

function filterCourseRecords(
  courses: CourseRecord[],
  query: string,
  level: CourseLevel | 'all',
  maxHours: number
): CourseRecord[] {
  const normalized = query.trim().toLocaleLowerCase();

  return courses.filter(course => {
    const titleMatches = course.title.toLocaleLowerCase().includes(normalized);
    const levelMatches = level === 'all' || course.level === level;
    const durationMatches = course.durationHours <= maxHours;
    return titleMatches && levelMatches && durationMatches;
  });
}

const sample: CourseRecord[] = [
  { id: 'a', title: 'Angular Basics', level: 'beginner', durationHours: 3 },
  { id: 'b', title: 'Advanced Forms', level: 'intermediate', durationHours: 8 },
  { id: 'c', title: 'Angular Routing', level: 'beginner', durationHours: 5 }
];

const result = filterCourseRecords(sample, 'angular', 'beginner', 4);
console.log(result.map(course => course.id)); // ['a']

const allShortCourses = filterCourseRecords(sample, '', 'all', 5);
console.log(allShortCourses.map(course => course.id)); // ['a', 'c']
```

The inclusive duration boundary means a course of exactly `maxHours` is retained. Add unit tests for a blank query, case-insensitive matching, each level, and the exact duration boundary.

## Further reading

- [Official documentation](https://angular.dev/overview) - consult the primary documentation for this chapter topic and current details.
