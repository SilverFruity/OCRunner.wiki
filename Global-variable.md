## If Have a clear value.

you can directly declare a gloabal var in scripts.

```objective-c
int value = 0;
NSString *string = "identifier";
```

## Pre-compile function

Example: `dispatch_once`. you shoul do like this.

```objective-c
// In Applicatoin file
[MFScopeChain.topScope setValue:[MFValue valueWithBlock:^void(dispatch_once_t *onceTokenPtr,
                                                              dispatch_block_t _Nullable handler){
    dispatch_once(onceTokenPtr,handler);
}] withIndentifier:@"dispatch_once"];
```

## Static variable

Example: `NSForegroundColorAttributeName`.

Way 1:

```objective-c
// In Applicatoin file
[MFScopeChain.topScope setValue:[MFValue valueWithObject:NSForegroundColorAttributeName] withIndentifier:@"NSForegroundColorAttributeName"];
```

Way 2:

```objective-c
// NSLog(@"%@",NSForegroundColorAttributeName) Result is: "NSColor"
// In Scripts
NSString *NSForegroundColorAttributeName = @"NSColor";
```



## Customize C Function

In Scrtips:

```objective-c
CGRect CGRectMake(CGFloat x, CGFloat y, CGFloat width, CGFloat height)
{
  CGRect rect;
  rect.origin.x = x; rect.origin.y = y;
  rect.size.width = width; rect.size.height = height;
  return rect;
}
```


