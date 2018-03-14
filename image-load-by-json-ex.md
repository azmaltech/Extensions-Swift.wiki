// image load by json

       let imageCache = NSCache<AnyObject, AnyObject>()

       class CustomImageView: UIImageView {
    
    var imageUrlString: String?
    
    func loadImageUsingUrlString(_ urlString: String) {
        
        //  ActivityIndicator.customActivityIndicatory(self., startAnimate: true)
        
        imageUrlString = urlString
        
        guard let urlEncoded = urlString.addingPercentEncoding(withAllowedCharacters: .urlQueryAllowed) else {
            print("Encoding not done")
            return
        }
        
        let url = URL(string: urlEncoded)
        
        image = nil
        
        if let imageFromCache = imageCache.object(forKey: urlString as AnyObject) as? UIImage {
            self.image = imageFromCache
            return
        }
        
        
        if let url = url {
            URLSession.shared.dataTask(with: url, completionHandler: {(myData, respones, error) in
                
                if error != nil {
                    print(error ?? 0)
                    return
                }
                
                if let myData = myData {
                    DispatchQueue.main.async(execute: {
                        
                        let imageToCache = UIImage(data: myData)
                        
                        if self.imageUrlString == urlString {
                            self.image = imageToCache
                        }
                        
                        if let imageToCache = imageToCache {
                            imageCache.setObject(imageToCache, forKey: urlString as AnyObject)
                        }
                    })
                }
                
            }).resume()
        }
          }
    
         }