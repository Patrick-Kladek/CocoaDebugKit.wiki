This class creates a Textual representation of your objects. 

Call this method and you get a nicely formatted output.

```objective-c
- (NSString *)descriptionForObject:(NSObject *)object
```

Usage:

```objective-c
// Create some object
Person *person = [[Person alloc] init];
[person setImage:[NSImage imageNamed:NSImageNameUser]];
[person setFirstName:@"Mark"];
[person setLastName:@"Johnson"];
[person setBirthday:[NSDate date]];


// Create description
CocoaDebugDescription *desc = [[CocoaDebugDescription alloc] init];
NSString *str = [desc descriptionForObject:person];
NSLog(@"%@", str);
```

Output:

```
2016-08-07 16:15:02.105 Test Application[50726:303] Person <0x600000055540> {
	(NSImage) image = <NSImage 0x60000026a840 Name=NSUser Size={32, 32} Reps=(
	    "NSCoreUIImageRep 0x0x60000026a4c0 Size={32, 32} ColorSpace=NSCalibratedRGBColorSpace BPS=0 Pixels=0x0 Alpha=YES drawOptions={\n    imageNameKey = \"image.User\";\n    widget = image;\n}"
	)>,
	(NSString) firstName = Mark,
	(NSString) lastName = Johnson,
	(NSDate) birthday = 2016-08-07 14:13:57 +0000,
}