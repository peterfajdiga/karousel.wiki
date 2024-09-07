If there's a specific application or window misbehaving, it's useful to be able to identify it.
Here are two methods to find its information.

### KWin debug console
1. Open _KWin debug console_
2. Find the problematic window in the tree view
   - If it's not clear which one it is, try closing as many windows as possible, then use the process of elimination
   - If it's still not clear, try the other method
3. Expand the window in the tree view and note the following properties:
   - caption
   - resourceClass
   - windowType

### KWin window rules
Note: Don't click apply at any point

1. Open KDE System Settings -> _Window Management_ -> _Window Rules_
2. Click on _Add New..._
3. Click on _Detect Window Properties_
4. Click on the window you wish to inspect
5. Note the following properties:
   - _Window class (application)_
   - _Window title_
   - _Window types_ (click on it to see the actual window type)
6. Click _Reset_ (we got what we needed, we don't need to add any window rules)