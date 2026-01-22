# tailwindcss-escape-character-css-generation-bug

# Test 1

Correct HTML output, incorrect CSS output

```jsx
<div className={"after:content-['\\a0_·_']"}>Bullet point</div>
```

```css
@layer utilities {
  .after\:content-\[\'\\\\a0_·_\'\] {
    &::after {
      --tw-content: "\\a0 · ";
      content: var(--tw-content);
    }
  }
}
```

# Test 2

Correct HTML output, correct CSS output

```jsx
<div className="after:content-['\a0_·_']">Bullet point</div>
```

```css
@layer utilities {
  .after\:content-\[\'\\a0_·_\'\] {
    &::after {
      --tw-content: "\a0 · ";
      content: var(--tw-content);
    }
  }
}
```

# Test 3

Correct HTML output, duplicate correct and incorrect CSS output

```jsx
{
  /* <div className="after:content-['\a0_·_']"/> */
}
<div className={"after:content-['\\a0_·_']"}>Bullet point</div>;
```

```css
@layer utilities {
  .after\:content-\[\'\\\\a0_·_\'\] {
    &::after {
      --tw-content: "\\a0 · ";
      content: var(--tw-content);
    }
  }
  .after\:content-\[\'\\a0_·_\'\] {
    &::after {
      --tw-content: "\a0 · ";
      content: var(--tw-content);
    }
  }
}
```
