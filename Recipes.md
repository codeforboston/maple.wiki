Cookin' Up Tasty Features

# Creating a New Page

Take a look at the `pages/bills.tsx` page:

```typescript
export default createPage({
  title: "Browse",
  Page: () => {
    return (
      <Container>
        <h1>Browse</h1>
        ...
      </Container>
    );
  },
});
```

Your page content goes in `Page`, and will be wrapped in a layout component. The page is rendered by `_app.tsx`.

# Creating a Component

## A Template

Suppose you're adding a `BillWidget` to the bill detail page. Add your component to the `components/bill` folder:

```tsx
// components/bill/BillWidget.tsx
import { FC } from "react";
import styled from "styled-components";

export const StyledWidget = styled.div`
  border-radius: 1rem;
  background: white;
  padding: 0.5rem 1rem 1rem 0.5rem;
  border: 1px solid var(--bs-red);
`;

export const BillWidget: FC<{ billId?: string }> = ({ billId }) => (
  <StyledWidget>
    {billId ? `This is bill ${billId}` : "No bill selected"}
  </StyledWidget>
);
```

Then create a story for it in `stories/billDetail`:

```tsx
// stories/billDetail/BillWidget.stories.tsx
import { ComponentStory } from "@storybook/react";
import { BillWidget } from "components/bill/BillWidget";
import { createMeta } from "stories/utils";

export default createMeta({
  title: "Bill Detail/BillWidget",
  component: BillWidget,
});

const Template: ComponentStory<typeof BillWidget> = (args) => (
  <BillWidget {...args} />
);

export const WithBillId = Template.bind({});
WithBillId.args = { billId: "H1234" };

export const WithoutBillId = Template.bind({});
WithoutBillId.args = {};
```

## File Organization

All components should live in the `components` directory and be grouped by feature. For example, components related to the bill detail page live under `components/bill`, and auth modals live under `auth`. There are many components that do not follow this pattern, but the goal is to consolidate around this in the future. For example there are several `About*` component folders that could be grouped under an `about` feature folder.

Files that export a single component should be named in title case after that component, like `bill/BillDetails.tsx`. The component should be exported as a named export, not a default export, for better intellisense:

```tsx
// bill/BillDetails.tsx
export const BillDetails = ({ billId }: { billId: string }) => { ... }
```

Other files should be named using `camelCase`. For example, `bills/types.ts` exports types shared across components. Files that export a mix of components and support functions like hooks should be named with `camelCase`, such as `legislatorSearch.tsx`, which exports both UI components and hooks.

Within a folder, modules can import other modules directly, such as `import { ChooseStance } from "./ChooseStance"` from `publish/SubmitTestimonyForm.tsx`. To import something between feature folders, use an `index.ts` file to re-export modules for easier importing:

```tsx
// bill/index.ts
export * from "./BillDetails"

// pages/bill.tsx
import { BillDetails } from "../components/bill"
...
```

When in doubt, do whatever makes sense to you. Contributions are more important than conventions.

## Styling

We heavily use [`react-bootstrap` components](https://react-bootstrap.github.io/getting-started/introduction/) and `bootstrap v5` [utility classes for spacing](https://getbootstrap.com/docs/5.2/utilities/spacing/) and [CSS variables for color](https://getbootstrap.com/docs/5.2/customize/css-variables/).

We have a small amount of global CSS for [customizing our Bootstrap theme](https://github.com/codeforboston/maple/blob/cac31209c9576e00f677453219d44a3773181ba8/styles/bootstrap.scss#L1) and external libraries.

All other styling should use either CSS modules or Styled Components. You can use style props directly for dynamically changing styling.

- CSS Modules
  - [`Card/Card.module.css`](https://github.com/codeforboston/maple/blob/cac31209c9576e00f677453219d44a3773181ba8/components/Card/Card.module.css)
  - [`Card/Card.tsx`](https://github.com/codeforboston/maple/blob/cac31209c9576e00f677453219d44a3773181ba8/components/Card/Card.tsx)
- Styled Components
  - [`bill/Status.tsx`](https://github.com/codeforboston/maple/blob/cac31209c9576e00f677453219d44a3773181ba8/components/bill/Status.tsx#L9)
- Style props
  - [Dynamic styles in `bill/TestimonyCounts.tsx`](https://github.com/codeforboston/maple/blob/cac31209c9576e00f677453219d44a3773181ba8/components/bill/TestimonyCounts.tsx#L92)
  - [Small components in `publish/ChooseStance.tsx`](https://github.com/codeforboston/maple/blob/cac31209c9576e00f677453219d44a3773181ba8/components/publish/ChooseStance.tsx#L38)

## Storybook

You should [create stories](https://storybook.js.org/docs/react/writing-stories/introduction) for your components to make it easy to see the UI in different states. All stories should go under the `stories` directory. See [`stories/components/cards/Card.stories.tsx`](https://github.com/codeforboston/maple/blob/cac31209c9576e00f677453219d44a3773181ba8/stories/components/cards/Card.stories.tsx#L1) for an example story.
