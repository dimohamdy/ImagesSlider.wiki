Welcome to the ImagesSlider wiki!


iOS Image Slider with time 

### it's easy to use it 

Pass Array of image name control and set time to change image

_    NSMutableArray *array = [[NSMutableArray alloc] init];_
    _for (int count = 120; count > 0; count--) {_
        _[array addObject:[NSString stringWithFormat:@"appicon%d.png",count]];_
    _}_
    _silderImage*obj=[[silderImage alloc]initWithImageOfView:imageView withImages:array changeEverySecend:1/60];_
    
    _[obj run];_

**Note**
1/60 of timer to make  human eye see images as animated