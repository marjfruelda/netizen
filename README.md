# Lesson Plan Generator

A comprehensive Python tool for educators to create, manage, and export customized lesson plans.

## Features

- **Structured Lesson Planning**: Create lesson plans with clear objectives, activities, and assessments
- **Multiple Templates**: Pre-built templates for common subjects (Biology, Algebra, Literature)
- **Learning Objectives**: Organize objectives by Bloom's Taxonomy levels
- **Activity Management**: Define activities with duration, materials, and step-by-step instructions
- **Assessment Tools**: Include formative and summative assessments with rubrics
- **Material Tracking**: Track required materials and calculate budgets
- **Validation**: Automatic validation to ensure complete lesson plans
- **Export**: Save and load lesson plans in JSON format
- **Customization**: Fully customizable for any subject and grade level

## Grade Levels Supported

- Elementary (K-5)
- Middle School (6-8)
- High School (9-12)
- College/University

## Lesson Types

- Lecture
- Discussion
- Hands-On Activity
- Project-Based
- Laboratory
- Seminar

## Installation

```bash
pip install -r requirements.txt
```

## Usage

### Basic Lesson Plan Creation

```python
from lesson_plan_generator import (
    LessonPlanGenerator, 
    GradeLevel, 
    LearningObjective,
    Activity,
    MaterialResource
)

# Create a basic lesson plan
lesson = LessonPlanGenerator.create_basic_lesson(
    title="Introduction to Python Programming",
    subject="Computer Science",
    grade_level=GradeLevel.HIGH_SCHOOL,
    duration_minutes=90,
    teacher_name="John Smith"
)

# Add learning objectives
lesson.add_objective(LearningObjective(
    "Students will understand basic Python syntax",
    "Understand"
))

# Add materials
lesson.add_material(MaterialResource(
    name="Computer with Python IDE",
    description="One per student",
    quantity=30,
    digital=True
))

# Add activities
intro = Activity(
    name="Introduction to Python",
    description="Brief overview of Python and its uses",
    duration_minutes=15,
    instructions=[
        "Show a brief video about Python",
        "Discuss real-world applications",
    ]
)
lesson.add_activity(intro)

# Validate the lesson plan
is_valid, issues = lesson.validate()

# Display the lesson plan
print(lesson)

# Save to JSON
lesson.save_to_json("my_lesson.json")
```

### Using Templates

```python
# Generate from a template
lesson = LessonPlanGenerator.generate_from_template('intro_biology')
# or
lesson = LessonPlanGenerator.generate_from_template('algebra')
# or
lesson = LessonPlanGenerator.generate_from_template('literature')
```

### Load Existing Lesson Plan

```python
lesson = LessonPlan.load_from_json("my_lesson.json")
```

## Class Structure

### LessonPlan
Main class representing a complete lesson plan with all components.

**Key Methods:**
- `add_objective()`: Add a learning objective
- `add_activity()`: Add an activity
- `add_assessment()`: Add an assessment
- `add_material()`: Add a material
- `validate()`: Validate the lesson plan completeness
- `save_to_json()`: Export to JSON
- `get_total_activity_duration()`: Calculate total activity time
- `get_materials_budget()`: Calculate material costs

### LearningObjective
Represents educational objectives organized by Bloom's Taxonomy levels.

### Activity
Represents lesson activities with duration, materials, and instructions.

### Assessment
Represents assessment methods with timing (formative/summative).

### MaterialResource
Represents physical or digital resources needed for the lesson.

### LessonPlanGenerator
Static methods for creating lesson plans and using templates.

## Example Output

```
================== LESSON PLAN ==================
Title: Introduction to Python Programming
Subject: Computer Science
Grade Level: High School (9-12)
Type: Lecture
Duration: 90 minutes
Date: June 24, 2026
Teacher: John Smith

LEARNING OBJECTIVES:
  • [Understand] Students will understand basic Python syntax
  • [Apply] Students will write and execute simple Python programs

ACTIVITIES:
  1. Introduction to Python (15 min)
     1. Show a brief video about Python
     2. Discuss real-world applications
  2. Hands-On Coding (60 min)
     1. Guide students through 'Hello World' program
     2. Have students modify the output

ASSESSMENTS:
  • Code Review (formative)
  • Practical Exercise (summative)

MATERIALS (Total Cost: $15.00):
  • Python Documentation Printouts (30) - Physical ($0.50)

==================================================
```

## Validation

The lesson plan validator checks for:
- Presence of learning objectives
- Presence of activities
- Total activity duration
- Presence of assessments
- Activity duration vs. lesson time

## Author

Created for educational planning and management.

## License

MIT License
