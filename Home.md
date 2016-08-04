FreeMe Grocery List App Design Document
[Back to top ^](#)

## Table of Contents
  * [App Design](#app-design)
	* [Objective](#objective)
	* [Audience](#audience)
	* [Experience](#experience)
  * [Technical](#technical)
	* [Screens](#Screens)
	* [External services](#external-services)
	* [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
	* [Week 1](#week-1)
	* [Week 2](#week-2)
	* [Week 3](#week-3)
	* [Week 4](#week-4)
	* [Week 5](#week-5)
	* [Week 6](#week-6)

---

### App Design

#### Objective
Allow users to easily make grocery lists on their phones

#### Audience
Anyone who needs to keep track of their grocery lists without making physical notes which can be misplaced.

#### Experience
People have many things to do and limited memory space to remember everything. Grocery lists are one of these things that are important to complete but may not be worth committing to memory. Grocery lists on paper usually get misplaced. Imagine being able to retrieve and organize your grocery lists in a simple, elegant way on your mobile phone. Free Up your memory for the important things in your life, with FREEME grocery list app.

[Back to top ^](#)

---

### Technical

#### Screens
* List of grocery lists
* Display list editor
* Display Item editor

#### External services
* [Realm](https://realm.io)
* Parse

#### Views, View Controllers, and other Classes
* Views
  * `ListListTableViewCell`
* View Controllers
  * `ListListTableViewController`
  * `DisplayListViewController`
  * `NewItemViewController`
* Other Classes and/or extensions
  * `RealmHelper`
  * `NSDate+ConvertToString`

#### Data models
* List Class
	* var arrayOfItems
        * var title
        * var modificationTime
        * var count
* Item Class
	* var name
        * var itemState // bought or not bought
        * var itemCategory
        * var itemCount
	* enum Category {
			case Beverages
			case Bakery
			case CannedGoods
			case Dairy
			case BakingGoods
			case FrozenFoods
			case Meat
			case FreshFood
			case Cleaning
			case PaperGoods
			case PersonalCare
			case BabyCare
		}

[Back to top ^](#)

---
### Paper Prototype:
Reason for test:
To assess whether the user can quickly and intuitively navigate to all the screens of my app

13 July 2016:
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1468393209/CAM02549_n0cv1a.jpg)
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1468393191/CAM02548_uodwnv.jpg)

15 July 2016:
Created basic UI tableviews, controllers and segues to test with fake data. Set up parse server, imported parse SDK but yet to parse data.
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1468552145/Screen_Shot_2016-07-15_at_11.05.09_AM_jitqec.png)

![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1468552789/Screen_Shot_2016-07-15_at_11.15.24_AM_cd8mq4.png)

![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1468552796/Screen_Shot_2016-07-15_at_11.15.57_AM_zfsovq.png)

![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1468552800/Screen_Shot_2016-07-15_at_11.16.28_AM_asmzrz.png)

![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1468552804/Screen_Shot_2016-07-15_at_11.16.48_AM_hybnid.png)

19 July 2016: Prototype with added screens and most of the core features
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1468892795/Screen_Shot_2016-07-19_at_9.44.10_AM_w4mr2y.png)

19 July 2016 - App flow:
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1468893501/Screen_Shot_2016-07-19_at_9.52.46_AM_bpj5sd.png) -> ![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1468893501/Screen_Shot_2016-07-19_at_9.55.44_AM_j57pje.png) -> ![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1468893501/Screen_Shot_2016-07-19_at_9.56.12_AM_xq8pta.png) -> ![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1468893501/Screen_Shot_2016-07-19_at_9.56.33_AM_fk9zxg.png)
-> error screen if itemNameTextField is empty when saving: ![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1468897462/Screen_Shot_2016-07-19_at_11.03.23_AM_mrrrpl.png)  

##21 July 2016 - more polished app:
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1469094731/Screen_Shot_2016-07-21_at_5.47.14_PM_dp9bvz.png)
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1469094733/Screen_Shot_2016-07-21_at_5.47.26_PM_iylglk.png)
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1469094731/Screen_Shot_2016-07-21_at_5.47.59_PM_lvwiex.png)
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1469094731/Screen_Shot_2016-07-21_at_5.48.40_PM_y7ovwd.png)
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1469094731/Screen_Shot_2016-07-21_at_5.48.19_PM_zud2f2.png)
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1469094732/Screen_Shot_2016-07-21_at_5.49.14_PM_bb8soi.png)

App shipped
App Icon
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1470287950/FreeMeIcon_jqcgy6.jpg)
Screenshots
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1470287951/iphone6plus_tfqr9d.jpg)
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1470287951/iphone6_hge9lg.jpg)
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1470287951/iphone5_rm77uw.jpg)
![](http://res.cloudinary.com/dw8sniwdq/image/upload/v1470287951/iphone5s_xqv3cx.jpg)

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]
#### Week 1
_planing your app_
* 2 days: Establish data model
* Set up project environment
* 3 days: Develop core app wireframe and application flow
* Create and populate table views

#### Week 2
_finishing a usable build_
* 2 days: Pass data through the seques
* 1 day: Set up data model in Parse
* 1-2 days: Test Realm for data persistence

#### Week 3
* 4 days:
  * 1 day: debug newListViewController and segues
  * 1 day: Improve UI - adjust collectionView cell sizes, spacing and padding to show 2-columns in screen and maximize auto-layout.
  * 1 day: Insert user hint/instruction for respective screens
  * 1 day: implement apple color schemes.  Green RGB 76-217-100, Yellow RGB 255-204-0 and Red.
* 1 day: implement parse and save states.

#### Week 4
* Make app icon
* Taking screenshots
* Write copy for App Store page
* Practice pitching for Demo Day


[Back to top ^](#)