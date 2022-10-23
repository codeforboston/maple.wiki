# Cookin' Up Tasty Features

## Creating a New Page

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
    )
  }
})
```

Your page content goes in `Page`, and will be wrapped in a layout component. The page is rendered by `_app.tsx`.
