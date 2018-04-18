### 定義
```swift:UIView+Ex.swift
    /// コーナー削る用
    ///
    /// - Parameter cornerRadius: 角丸
    func cutOffCorners(_ corners: UIRectCorner, radii: CGFloat) {
        let maskPath = UIBezierPath(roundedRect: bounds, byRoundingCorners: corners,
                                    cornerRadii: CGSize(width: radii, height: radii))
        let maskLayer = CAShapeLayer()
        maskLayer.path = maskPath.cgPath
        layer.mask = maskLayer
    }
```

### 利用側
```swift:xxx.swift
view.cutOffCorners([.topLeft, .topRight], radii: 3.0)
```