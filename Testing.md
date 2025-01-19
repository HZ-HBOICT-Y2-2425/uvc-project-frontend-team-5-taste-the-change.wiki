This page outlines the testing strategy for the SvelteKit application, focusing on unit test execution, static code analysis, and increasing code coverage over sprints.

## Table of Contents

1. [Unit Tests Execution](#unit-tests-execution)  
   - [Local Testing](#local-testing)  
   - [Pipeline Testing](#pipeline-testing)  
2. [Static Code Analysis](#static-code-analysis)  
   - [Linter (ESLint)](#linter-eslint)  
   - [Advanced Static Analysis](#advanced-static-analysis)  
3. [Increasing Code Coverage](#increasing-code-coverage)  
   - [Generating Code Coverage Reports](#generating-code-coverage-reports)  
4. [Summary](#summary)  

## Unit Tests Execution - Local Testing

Unit tests are executed locally inside the IDE using Jest. Below is an example:

```javascript
import { render } from '@testing-library/svelte';
import LandingPage from '../routes/landing/+page.svelte';

describe('Landing Page', () => {
  it('renders the landing page correctly', () => {
    // Render the landing page component
    const { getByText } = render(LandingPage);

    // Test if certain content exists (adjust to what should be on your homepage)
    expect(getByText('Embrace a greener plate. One Bite at a Time.')).toBeInTheDocument();
  });
});
```

**Run the tests locally with:**

```bash
npm run test
```

## Pipeline Testing
Unit tests are automatically executed inside the development pipeline. The following pipeline step ensures all tests pass:

**yaml file - step 5** (see picture below)
```bash
- name: Run Tests
  run: npm run test
  continue-on-error: false
```
![image](https://github.com/user-attachments/assets/2c73a6f8-f573-4017-82f1-f126a1ee1605)

## Linter (ESLint)
The pipeline includes a linter step using ESLint, configured to follow the team's coding standards. The linter checks code quality and enforces consistency.

**yaml file - step 4** (see picture below)
```bash
- name: Run Linter (ESLint)
  run: npx eslint . --max-warnings=-1
  continue-on-error: true
```
![image](https://github.com/user-attachments/assets/1e023e03-1a75-4432-aef0-211c70477868)

## Advanced Static Analysis
Advanced static code analysis tools like SonarQube or CodeClimate are used to generate reports on:

Code smells
Cyclomatic complexity
Code coverage
Example integration for SonarQube:

yaml
Code kopiëren
- name: Run SonarQube Analysis
  uses: sonarsource/sonarqube-scan-action@v1
  with:
    host-url: ${{ secrets.SONAR_HOST_URL }}
    token: ${{ secrets.SONAR_TOKEN }}
Increasing Code Coverage
The team commits to increasing code coverage each sprint, proven with output from metrics tools like Jest or SonarQube.

Generating Code Coverage Reports
Run Jest with coverage enabled:

bash
Code kopiëren
jest --coverage
This generates metrics for:

Statements covered
Branches covered
Functions covered
Reports are reviewed and used to guide development efforts to improve test coverage.

Summary
The testing strategy ensures that:

Unit tests are executed both locally and within the CI/CD pipeline.
Static code analysis tools enforce coding standards and identify improvement areas.
Code coverage increases with every sprint.
By implementing these practices, the team ensures the quality, maintainability, and reliability of the application.

![image](https://github.com/user-attachments/assets/d8d46a57-7d7c-4e0e-8ae8-32db537251fb)

