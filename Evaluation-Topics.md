* Handle phone links that already containing "tel" prefix. Issue Reproducible with demo bot and utterance "Demo 6".
* Remove limitation “Animated images (GIF), as part of a bot response, will be viewed as static image”
  * Suggestion: replace dependency “URLImage” with better library, e.g. “SDWebImageSwiftUI” (prototype https://github.com/MarcoEidinger/cloud-sdk-ios-cai/tree/sdimage)
  * Note: native asyncImage support in iOS 15 did not support GIFs (last checked in Xcode 13 Beta 2)
* Button label position & size in object card
  * <img width="661" alt="gap4" src="https://user-images.githubusercontent.com/4176826/127938010-92afd940-6743-4765-87b6-da9423655e61.png">
* Adjust Spacing in object card
  * <img width="671" alt="gap6" src="https://user-images.githubusercontent.com/4176826/127937934-92dc5983-f62d-4918-b48c-82479728f24e.png">
  * <img width="663" alt="gap15" src="https://user-images.githubusercontent.com/4176826/127937947-526ef255-494f-4d17-ba6c-6c38a47cde37.png">
  * <img width="675" alt="gap8" src="https://user-images.githubusercontent.com/4176826/127937957-518b83d4-d103-4116-a163-fee9970b8853.png">
* Update color palette
  * <img width="668" alt="gap14" src="https://user-images.githubusercontent.com/4176826/127937965-201fed99-f873-4cfb-ae92-1e5243e3d513.png">
* Misc
  * <img width="675" alt="gap16" src="https://user-images.githubusercontent.com/4176826/127937983-e6d86a37-329e-4525-8336-a988192f37ca.png">
  * <img width="687" alt="gap7" src="https://user-images.githubusercontent.com/4176826/127937970-e3973cb7-0383-44ab-98a8-2b36cab4650e.png">
* Remove limitation “No support for GitHub Flavored Markdown”
  * Suggestion: Evaluate native markdown support of SwiftUI in iOS 15
* Handling long messages
  * <img width="666" alt="gap9" src="https://user-images.githubusercontent.com/4176826/127938001-f8c28113-1705-4aba-895c-acc463409cc6.png">
* Carousel control
  * <img width="667" alt="gap2" src="https://user-images.githubusercontent.com/4176826/127937928-49cb1d86-77bc-4681-9368-ae5936eac438.png">


