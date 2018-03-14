// to change image color

         extension UIImageView {
    func tintImageColor(color : UIColor) {
        self.image = self.image?.withRenderingMode(UIImageRenderingMode.alwaysTemplate)
        self.tintColor = color
      }
      }
