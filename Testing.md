# Testing Strategy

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

## Unit Tests Execution

### Local Testing

Unit tests are executed locally inside the IDE using Jest. Below is an example:

```javascript
// sum.js
function sum(a, b) {
  return a + b;
}
export default sum;

// sum.test.js
import sum from './sum';

test('adds 1 + 2 to equal 3', () => {
  expect(sum(1, 2)).toBe(3);
});
```

Run the tests locally with:

```bash
npm test
```

### Pipeline Testing
Unit tests are automatically executed inside the development pipeline. The following pipeline step ensures all tests pass:

yaml
Code kopiëren
- name: Run Tests
  run: npm run test
  continue-on-error: false
Static Code Analysis
Linter (ESLint)
The pipeline includes a linter step using ESLint, configured to follow the team's coding standards. The linter checks code quality and enforces consistency.

Pipeline step:

yaml
Code kopiëren
- name: Run Linter (ESLint)
  run: npx eslint . --max-warnings=-1
  continue-on-error: true
Advanced Static Analysis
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

![image](https://github.com/user-attachments/assets/8c60cb78-91d8-4f32-912a-56f0284e7515)
