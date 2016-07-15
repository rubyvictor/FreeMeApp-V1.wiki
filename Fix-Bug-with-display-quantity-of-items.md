class List {
    
    var arrayOfItems: [Item] = []
    var title: String = ""
    var modificationTime = NSDate()
    var quantity: Int {
        get {
            var sumQuantity = 0
            for item in arrayOfItems {
               sumQuantity += item.quantity
            }
            
            return sumQuantity
        }
    }
    
    
    
}

//and use interpolation to display number of items for each list in the listViewController

cell.listNumberOfItemsLabel.text = "\(list.quantity) items "