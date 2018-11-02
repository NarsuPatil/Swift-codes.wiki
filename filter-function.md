



let dict11  = arrActiveTours.filter { dict in
            let dict1 = dict as! NSDictionary
           
            if (dict1["F31_NAME"] as! NSString).lowercased.contains(searchText.lowercased()) || (dict1["F_TCD"] as! NSString).lowercased.contains(searchText.lowercased()) || (dict1["TOURNAME"] as! NSString).lowercased.contains(searchText.lowercased()){
                return true

            }
            return false
        }