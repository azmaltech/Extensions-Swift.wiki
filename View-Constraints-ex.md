// constraint
 
   just add below two line for constraint from viewController

      //addConstraintsWithFormat("H:|[v0]|", views: productImage)
        //addConstraintsWithFormat("V:|[v0]|", views: productImage)

          extension UIView {
    func addConstraintsWithFormat(_ format: String, views: UIView...) {
        var viewsDictionary = [String: UIView]()
        for (index, view) in views.enumerated() {
            let key = "v\(index)"
            view.translatesAutoresizingMaskIntoConstraints = false
            viewsDictionary[key] = view
        }
        
        addConstraints(NSLayoutConstraint.constraints(withVisualFormat: format, options: NSLayoutFormatOptions(), metrics: nil, views: viewsDictionary))
          }
    
         }
