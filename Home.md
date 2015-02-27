#UICustomActionSheet

Fully customizable iOS 7/8 style `UIActionSheet` replacement. Compatible with iOS 5, 6, 7, and 8. Uses the same methods as UIActionSheet does but you can customize next properties:


##How to use


Simply init UICustomActionSheet object in same way you do with UIActionSheet:

    UICustomActionSheet *actionSheet = [[UICustomActionSheet alloc] initWithTitle:@"Hello World" delegate:self buttonTitles:@[@"Bottom button",@"Top button"]];

To present UICustomActionSheet in your view use the same method:

    [actionSheet showInView:self.view];

For handling UICustomActionSheet's events, presenting controller must implement `UICustomActionSheetDelegate`'s method:

    -(void)customActionSheet:(UICustomActionSheet *)customActionSheet clickedButtonAtIndex:(NSInteger)buttonIndex{
        NSLog(@"%d",buttonIndex);
    }

Feel free to set `nil` for `title` if you don't want it to be shown in your ActionSheet.  Do any customization stuff you need:

##Customization using methods

`-(void)setButtonColors:(NSArray *)colors` - method to set an array of buttons colors. If `colors` contains less than buttons count in UICustomActionSheet, all next buttons will be colored with `tintColor` (default `grayColor`) 


`-(void)setTitle:(NSString *)caption andSubtitle:(NSString *)subtitle` - set title and subtitle to UICustomActionSheet. Both values is `nil` as default. 


##Customization using properties


###Colors


`tintColor` - standard color for UICustomActionSheet's buttons


`backgroundColor` - color for panel background. Set it with `[UIColor clearColor]` value to make it transparent 


`titleColor` - title color for UICustomActionSheet. Standard value is `whiteColor`


`subtitleColor` - subtitle color for UICustomActionSheet. Standard value is `lightGrayColor`


`buttonsTextColor` - button's text color for normal state . Standard value is `whiteColor`


###Title and subtitle font size 


`subtitle` - subtitle text. It will doesn't effect if it's `nil`


`subtitleFontSize` - `float` value for subtitle text font size. Default value `14.0`


`title` - main title text. It will doesn't effect if it's `nil`


`titleFontSize` - `float` value for title text font size. The default value `22.0`

###Background customization

`blurredBackground` - `bool` value. Set `NO` if you don't want to blur UICustomActionSheet presenter view. The default value `YES`


`claerArea` - `CGRect` value. Receives rect which wont be blurred in case when `blurredBackground = YES`
