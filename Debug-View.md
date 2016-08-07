This NSView subclass adds Textfields and other Views to create a visual represatation of your data. Here is a example of a Person object:

```objective-c
@interface Person : NSObject

@property (nonatomic) NSImage *image;
@property (nonatomic) NSString *firstName;
@property (nonatomic) NSString *lastName;
@property (nonatomic) NSDate *birthday;

- (id)debugQuickLookObject;

@end



@implementation Person

- (id)debugQuickLookObject
{
	pkDebugView *view = [pkDebugView debugViewWithAllPropertiesOfObject:self includeSuperclasses:YES];
	
	return view;
}

@end
```

And the output will look like this:

<img src=https://github.com/Patrick-Kladek/pkDebugFramework/blob/master/Doc/Person.png>

# Create Views

With this methods you can create debugView with a single line of code.

## Class Methods

`+ (pkDebugView *)debugView;` Will create an empty DebugView and you have to add data manually.

`+ (pkDebugView *)debugViewWithAllPropertiesOfObject:(NSObject *)obj includeSuperclasses:(BOOL)include;` Will create a DebugView with all properties of the given object. The includeSuperclasses option will also add all properties from Superclasses. If you only want the properties from your current class set this option to false;

`+ (pkDebugView *)debugViewWithProperties:(NSString *)properties ofObject:(NSObject *)obj;` Will create a debugView with only the allowed properties. Therefore the properties string must be in following format `foo, bar` and so on (were foo & bar are the properties seperated with a ","). Please be careful and make no typing erros in this string because otherwise the generated output may not be valid.


## Instance Methods

With this methods you can customize existing DebugViews. 

### Set Title

When you create the DebugView on your own use this method to add a title

```objective-c
-(void)setTitle:(NSString *)title
``` 

### Add Properties

You can either add some properties by specifing the properties in an NSString or simply add all

```objective-c
- (void)addProperties:(NSString *)string fromObject:(NSObject *)obj;

- (void)addAllPropertiesFromObject:(NSObject *)obj includeSuperclasses:(BOOL)include;
```



Alternativly you can create you debugView on your own.

```obective-c
- (void)addLineWithDescription:(NSString *)desc string:(NSString *)value;
- (void)addLineWithDescription:(NSString *)desc integer:(NSInteger)integer;
- (void)addLineWithDescription:(NSString *)desc unsignedInteger:(NSUInteger)uinteger;
- (void)addLineWithDescription:(NSString *)desc longnumber:(long long)number;
- (void)addLineWithDescription:(NSString *)desc unsignedLongnumber:(unsigned long long)number;
- (void)addLineWithDescription:(NSString *)desc floating:(double)floating;
- (void)addLineWithDescription:(NSString *)desc boolean:(BOOL)boolean;
- (void)addLineWithDescription:(NSString *)desc image:(NSImage *)image;
- (void)addLineWithDescription:(NSString *)desc date:(NSDate *)date;
- (void)addLineWithDescription:(NSString *)desc view:(NSView *)view;
```

# Save Debug Views
You can also save the created view by simple calling one of the following methods

```objective-c
- (void)saveDebugView;	// will use self.saveUrl and call the following method
- (BOOL)saveDebugViewToUrl:(NSURL *)url;
```