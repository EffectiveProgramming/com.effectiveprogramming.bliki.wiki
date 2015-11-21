# Creation

```objectivec
CGRect frame = self.view.bounds;
NSSplitView *_splitView = [[NSSplitView alloc] initWithFrame:frame];
_splitView.translatesAutoresizingMaskIntoConstraints = YES;
_splitView.autoresizingMask = NSViewWidthSizable | NSViewHeightSizable;
_splitView.vertical = YES;
_splitView.dividerStyle = NSSplitViewDividerStyleThin;
```