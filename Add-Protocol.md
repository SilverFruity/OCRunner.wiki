Same to Objective-C
## Example:
```Objective-C
//it will create a Protocol named 'Protocol1' in runtime
@protocol Protocol1 <NSObject>
@property (nonatomic,copy)NSString *name;
-(NSUInteger)getAge;
-(void)setAge:(NSUInteger)age;
@end
@protocol Protocol2 <Protocol1>
- (void)sleep;
@end
```