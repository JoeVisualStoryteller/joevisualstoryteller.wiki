# 💻 Code Snippets & Patterns

Collection of useful code patterns, snippets, and best practices from the portfolio project.

---

## 🎯 TypeScript Interface Patterns

### Comprehensive Resume Data Types

```typescript
// src/types/resume.ts
export interface PersonalInfo {
  firstName: string;
  lastName: string;
  email: string;
  phone: string;
  location: string;
  portfolioUrl: string;
  linkedin: string;
  github: string;
}

export interface WorkExperience {
  id: string;
  company: string;
  position: string;
  startDate: string;
  endDate: string;
  current: boolean;
  description: string[];
}

export interface Education {
  id: string;
  institution: string;
  degree: string;
  field: string;
  startDate: string;
  endDate: string;
  gpa?: string;
}

export interface Skill {
  id: string;
  name: string;
  category: string;
  level: number;
}

export interface Project {
  id: string;
  name: string;
  description: string;
  technologies: string[];
  url?: string;
}

export interface ResumeData {
  personalInfo: PersonalInfo;
  summary: string;
  experience: WorkExperience[];
  education: Education[];
  skills: Skill[];
  projects: Project[];
}

// Union type for section management
export type ResumeSection =
  | 'personal'
  | 'summary'
  | 'experience'
  | 'education'
  | 'skills'
  | 'projects';
```

**Key Takeaways:**
- Use interfaces for object shapes
- Optional properties with `?`
- Array types for collections
- Union types for limited string options
- Descriptive property names

---

## ⚛️ React Component Patterns

### Functional Component with TypeScript

```typescript
import React from 'react';

interface ComponentProps {
  title: string;
  description: string;
  items: string[];
  onItemClick?: (item: string) => void;
}

const ListComponent: React.FC<ComponentProps> = ({
  title,
  description,
  items,
  onItemClick
}) => {
  return (
    <div className="container mx-auto p-6">
      <h2 className="text-3xl font-bold mb-4">{title}</h2>
      <p className="text-gray-600 mb-6">{description}</p>

      <ul className="space-y-2">
        {items.map((item, index) => (
          <li
            key={index}
            onClick={() => onItemClick?.(item)}
            className="p-3 bg-white rounded shadow hover:shadow-md transition-shadow cursor-pointer"
          >
            {item}
          </li>
        ))}
      </ul>
    </div>
  );
};

export default ListComponent;
```

**Best Practices:**
- Define prop interfaces
- Use optional props with `?`
- Provide default values when appropriate
- Use semantic HTML elements
- Apply Tailwind classes for styling

---

## 🎨 Tailwind CSS Patterns

### Responsive Card Component

```tsx
<div className="bg-white rounded-lg shadow-md hover:shadow-xl transition-shadow duration-300 p-6">
  <h3 className="text-xl font-semibold text-gray-800 mb-2">
    Card Title
  </h3>
  <p className="text-gray-600 mb-4">
    Card description with gray text
  </p>
  <button className="bg-blue-500 hover:bg-blue-600 text-white font-medium py-2 px-4 rounded transition-colors">
    Action Button
  </button>
</div>
```

### Responsive Grid Layout

```tsx
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
  {items.map(item => (
    <div key={item.id} className="p-4 border rounded">
      {/* Card content */}
    </div>
  ))}
</div>
```

### Flexbox Patterns

```tsx
{/* Center content horizontally and vertically */}
<div className="flex items-center justify-center min-h-screen">
  <div>Centered Content</div>
</div>

{/* Space between items */}
<div className="flex justify-between items-center p-4">
  <span>Left</span>
  <span>Right</span>
</div>

{/* Responsive flex direction */}
<div className="flex flex-col md:flex-row gap-4">
  <div>Item 1</div>
  <div>Item 2</div>
</div>
```

---

## 📄 PDF Export Pattern

### PDF Generation with Error Handling

```typescript
import jsPDF from 'jspdf';
import html2canvas from 'html2canvas';

const exportToPDF = async (elementId: string, filename: string) => {
  try {
    const element = document.getElementById(elementId);
    if (!element) {
      throw new Error('Element not found');
    }

    // Convert HTML to canvas
    const canvas = await html2canvas(element, {
      scale: 2,
      logging: false,
      useCORS: true,
    });

    // Create PDF
    const imgData = canvas.toDataURL('image/png');
    const pdf = new jsPDF({
      orientation: 'portrait',
      unit: 'mm',
      format: 'a4',
    });

    const pdfWidth = pdf.internal.pageSize.getWidth();
    const pdfHeight = (canvas.height * pdfWidth) / canvas.width;

    pdf.addImage(imgData, 'PNG', 0, 0, pdfWidth, pdfHeight);
    pdf.save(`${filename}.pdf`);

    return { success: true };
  } catch (error) {
    console.error('PDF export failed:', error);
    return {
      success: false,
      error: error instanceof Error ? error.message : 'Unknown error'
    };
  }
};

// Usage:
// const result = await exportToPDF('resume-container', 'John_Doe_Resume');
```

**Key Features:**
- Async/await for promises
- Error handling with try/catch
- Type-safe error messages
- Configurable PDF settings
- Auto-generated filenames

---

## 🔄 State Management Patterns

### useState with TypeScript

```typescript
import { useState } from 'react';

interface FormData {
  name: string;
  email: string;
  message: string;
}

const ContactForm: React.FC = () => {
  const [formData, setFormData] = useState<FormData>({
    name: '',
    email: '',
    message: '',
  });

  const [errors, setErrors] = useState<Partial<FormData>>({});
  const [isSubmitting, setIsSubmitting] = useState(false);

  const handleChange = (field: keyof FormData) => (
    e: React.ChangeEvent<HTMLInputElement | HTMLTextAreaElement>
  ) => {
    setFormData(prev => ({
      ...prev,
      [field]: e.target.value,
    }));
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setIsSubmitting(true);

    // Validation and submission logic

    setIsSubmitting(false);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        value={formData.name}
        onChange={handleChange('name')}
        className="border rounded px-3 py-2"
      />
      {/* More fields... */}
    </form>
  );
};
```

---

## 🛣️ React Router Patterns

### Route Configuration

```typescript
import { BrowserRouter, Routes, Route } from 'react-router';

const App = () => {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/resume" element={<ResumePage />} />
        <Route path="/resume-builder" element={<ResumeBuilder />} />
        <Route path="/projects" element={<ProjectsPage />} />
        <Route path="*" element={<NotFoundPage />} />
      </Routes>
    </BrowserRouter>
  );
};
```

### Navigation with Link

```typescript
import { Link } from 'react-router';

const Navigation = () => {
  return (
    <nav className="flex gap-4">
      <Link
        to="/"
        className="text-blue-500 hover:text-blue-700"
      >
        Home
      </Link>
      <Link
        to="/resume"
        className="text-blue-500 hover:text-blue-700"
      >
        Resume
      </Link>
    </nav>
  );
};
```

---

## 🎭 Conditional Rendering Patterns

### Loading States

```typescript
const DataDisplay: React.FC = () => {
  const [data, setData] = useState<Data[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  if (loading) {
    return (
      <div className="flex justify-center items-center h-64">
        <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-500" />
      </div>
    );
  }

  if (error) {
    return (
      <div className="bg-red-100 border border-red-400 text-red-700 px-4 py-3 rounded">
        <p>Error: {error}</p>
      </div>
    );
  }

  return (
    <div>
      {data.length === 0 ? (
        <p className="text-gray-500">No data available</p>
      ) : (
        <ul>
          {data.map(item => (
            <li key={item.id}>{item.name}</li>
          ))}
        </ul>
      )}
    </div>
  );
};
```

---

## 🔧 Utility Functions

### Date Formatting

```typescript
export const formatDate = (dateString: string): string => {
  const date = new Date(dateString);
  return date.toLocaleDateString('en-US', {
    year: 'numeric',
    month: 'long',
    day: 'numeric',
  });
};

// Usage: formatDate('2024-10-25') => "October 25, 2024"
```

### Array Utilities

```typescript
// Remove duplicate items
export const unique = <T,>(array: T[]): T[] => {
  return Array.from(new Set(array));
};

// Group items by property
export const groupBy = <T,>(
  array: T[],
  key: keyof T
): Record<string, T[]> => {
  return array.reduce((result, item) => {
    const groupKey = String(item[key]);
    if (!result[groupKey]) {
      result[groupKey] = [];
    }
    result[groupKey].push(item);
    return result;
  }, {} as Record<string, T[]>);
};
```

---

## 🎯 Common Patterns Summary

### DRY Principle
- Extract repeated code into components
- Create utility functions for common operations
- Use centralized data sources

### Type Safety
- Define interfaces for all data structures
- Use strict TypeScript mode
- Avoid `any` type

### Component Design
- Keep components small and focused
- Use props for configuration
- Implement proper error boundaries

### Styling
- Use Tailwind utility classes
- Follow mobile-first approach
- Maintain consistent spacing and colors

---

[[Home]] | [[Development-Workflow]] | [[Skills-Deep-Dive]]