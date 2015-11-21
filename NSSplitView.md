### Creation

```ObjectiveC
CGRect frame = self.view.bounds;
NSSplitView *splitView = [[NSSplitView alloc] initWithFrame:frame];
splitView.translatesAutoresizingMaskIntoConstraints = YES;
splitView.autoresizingMask = NSViewWidthSizable | NSViewHeightSizable;
```

### Configure

```ObjectiveC
splitView.vertical = YES;
splitView.dividerStyle = NSSplitViewDividerStyleThin;
```