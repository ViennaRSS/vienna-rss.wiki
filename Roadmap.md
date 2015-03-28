# Roadmap
Feel free to add your ideas for Vienna here!

## 3.0.x
Last version to support 32-bit systems and Snow Leopard (10.6.8).
Mainly bug fixes but minor features can be back-ported from 3.1.x where appropriate.
Suggest we re-factor as much as possible in the branch before creating 3.1.x. The cleaner code base will make the conversion to modern Objective-C much easier.


## 3.1.x
64-bit and 10.7 or 10.8 is the minimum requirement here. If we are keeping 3.0.x in decent shape then there is no reason we can't make 10.8 the minimum. This will make localisation much easier with the auto-layout enhancements. 
Some suggestions are:
* Auto-layout and [Base Localisation](https://developer.apple.com/library/mac/documentation/MacOSX/Conceptual/BPInternational/Introduction/Introduction.html)
* ARC
* Modern Objective-C (2.0) syntax
* Migrate from ASIHTTPRequest to AFNetworking
* [MVVM](https://en.wikipedia.org/wiki/Model_View_ViewModel) re-factor (framework candidate : [ReactiveViewModel](https://github.com/ReactiveCocoa/ReactiveViewModel) - version 0.2 if we target 10.7+, version 0.3 if we target 10.8+)
* Package the XML parsing as a separate library? (framework candidate : [Ono](https://github.com/mattt/Ono))
* Replace PXListView with an enhanced NSTableView
* Unit tests

## 4.0.x 
iOS version would be possible here if the MVVM re-factor is successful.
* iOS support?