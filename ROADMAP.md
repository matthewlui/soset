# SoSet Roadmap: UIKit Components Support

## Overview
SoSet provides a convenient way to set UIControl properties for different states (normal, selected, highlighted, disabled, focused) using `UIControlStateVar&lt;T&gt;` and `UISetter`.

## Currently Supported Components &amp; Properties

### UIButton (via `Button` alias)
- `backgroundImage`
- `titleColor`
- `titleShadowColor`
- `title`
- `attributedTitle`
- `image`

### UISlider
- `maximumTrackImage` (`.maxTrackImage`)
- `minimumTrackImage` (`.minTrackImage`)

## TODO: Add Support for More Components
Priority: High to Low

### High Priority (Core Controls)
1. **UISegmentedControl**
   - `setBackgroundImage(for:)`
   - `setContentPositionAdjustment(for:)`
   - `setDividerImage(for:)`
   - `setImage(for:)`
   - `setTitleTextAttributes(for:)`
   - `setTitle(for:)` (text)

2. **UISwitch**
   - `thumbTintColor(for:)` → Add state-aware if possible (UISwitch has limited state setters)
   - `onTintColor(for:)`
   - `backgroundImage(for:)` (iOS 13+)
   - `onImage`, `offImage`

3. **UIStepper**
   - `backgroundImage(for:)`
   - `decrementImage(for:)`
   - `incrementImage(for:)`
   - `dividerImage(for:)`

### Medium Priority
1. **UITextField** (UIControl subclass)
   - Focus on `textColor`, `font` via attributed (but limited state setters)

2. **UITextView**, **UILabel** (not UIControl, but extend similarly?)

3. **UIPageControl**
   - `pageIndicatorTintColor`, `currentPageIndicatorTintColor` (limited states)

4. **UIDatePicker**, **UIPickerView** (limited)

### Low Priority / Nice-to-Have
- Add more `UISetter` cases: e.g., `font(UIControlStateVar&lt;UIFont&gt;)` for titles.
- Support `backgroundColor` for views (UIView extension?).
- Custom controls.
- Full state coverage including `.application`, `.reserved`.

## Next Steps
1. Implement UISegmentedControl extension.
2. Update README with new examples.
3. Add unit tests.
4. Bump version &amp; podspec.

Contributions welcome! 🎉