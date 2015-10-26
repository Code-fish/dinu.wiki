//: Playground - noun: a place where people can play

import UIKit
import Contacts
import ContactsUI


/*The contact class (CNContact) is a thread-safe, immutable value object of contact properties, such as the contact’s name, image, or phone numbers. The contact class is like NSDictionary; it has a mutable subclass CNMutableContact you can use to modify contact properties. For contact properties that can have multiple values, such as phone numbers or email addresses, an array of CNLabeledValue objects is used. The labeled value class is a thread-safe, immutable tuple of labels and values. Labels describe each value to the user, allowing differentiation such as home and work phone numbers. The Contacts framework provides some predefined labels and you can create your own custom labels.

    1. CNContact 只读；有一个子类CNMutableContact，支持修改联系人属性
    2. 使用CNLabeledValue对象（元组），用于对一些属性做并集，
*/


//MARK: - Contact对象

let contact = CNMutableContact()

contact.imageData = NSData()

contact.givenName = "ning"
contact.familyName = "zhang"


//MARK: - CNLabeledValue

/*
1. The CNLabeledValue 只用于CNContact的属性
2. 下面这些属性用到CNLabelValue

    var emailAddresses: [CNLabeledValue] { get }                邮箱地址     value: NSString
    var phoneNumbers: [CNLabeledValue] { get }                  手机号       value: CNPhoneNumber
    var dates: [CNLabeledValue] { get }                         纪念日       value: NSDateComponents
    var socialProfiles: [CNLabeledValue] { get }                社交资料     value: CNSocialProfile
    var urlAddresses: [CNLabeledValue] { get }                  URL地址      value: NSString
    var postalAddresses: [CNLabeledValue] { get }               邮编         value: CNPostalAddress
    var contactRelations: [CNLabeledValue] { get }              关系         value: CNContactRelation
    var instantMessageAddresses: [CNLabeledValue] { get }       IM地址       value: CNInstantMessageAddress
*/


let homeEmail = CNLabeledValue(label: CNLabelHome, value: "znku@qq.com")
let workEmail = CNLabeledValue(label: CNLabelWork, value: "znku89@qq.com")

contact.emailAddresses = [homeEmail,workEmail]  //[CNLabeledValue]的数组哦


contact.phoneNumbers = [CNLabeledValue(label: CNLabelPhoneNumberiPhone, value: CNPhoneNumber(stringValue: "15695716251"))]


//MARK: - CNMutablePostalAddress:CNPostalAddress
let homeAddress = CNMutablePostalAddress()
homeAddress.street = "西溪路525号"
homeAddress.city = "杭州市"
homeAddress.state = "浙江省"
homeAddress.country = "中国"
homeAddress.postalCode = "310000"
homeAddress.ISOCountryCode = "+86"

contact.postalAddresses = [CNLabeledValue(label: CNLabelHome, value: homeAddress)]



let myBirthday = NSDateComponents()
myBirthday.day = 16
myBirthday.month = 3
myBirthday.year = 1989

contact.birthday = myBirthday


let store = CNContactStore()
let saveRequest = CNSaveRequest()
saveRequest.addContact(contact, toContainerWithIdentifier: nil)
try store.executeSaveRequest(saveRequest)


//MARK: - 格式化和本地化

//姓名格式化
let fullName = CNContactFormatter.stringFromContact(contact, style: .FullName)
print(fullName)

let postalString = CNPostalAddressFormatter.stringFromPostalAddress(homeAddress, style: .MailingAddress)
print(postalString)

/* Fetching读取联系人 Contacts

1. You can fetch contacts using the contact store (CNContactStore), which represents the user's contacts database.
2. It encapsulates封装 all I/O operations and is responsible for fetching and saving of contacts and groups.
3. Because the contact store methods are synchronous同步的, it is recommended that you use them on background threads后台线程.
4. If needed, you can safely send immutable fetch results back to the main thread.
5. The Contacts framework provides several ways to constrain contacts returned from a fetch, including predefined predicates预定义的联想 and keysToFetch arrays查询关键词数组.

*/

let predicate: NSPredicate = CNContact.predicateForContactsMatchingName("ning")


let story = CNContactStore()
let contacts = try story.unifiedContactsMatchingPredicate(CNContact.predicateForContactsMatchingName("ning"), keysToFetch: [CNContactGivenNameKey,CNContactFamilyNameKey])


//Fetching contacts with key descriptors
let keysToFecth = [CNContactEmailAddressesKey, CNContactFormatter.descriptorForRequiredKeysForStyle(.FullName)]


/*Privacy

1.  Users can grant or deny access to contact data on a per-application basis. 用户可以禁止你访问通讯录
2.  Any call to CNContactStore will block the application while the user is being asked to grant or deny access. 
3.  Note that the user is prompted only the first time access is requested; any subsequent CNContactStore calls use the existing permissions. 
4.  To avoid having your app’s UI main thread block for this access, you can use either the asynchronous method [CNContactStore requestAccessForEntityType:CNEntityTypeContacts completionHandler:] or dispatch调度，分发 your CNContactStore usage to a background thread.
*/



/*Partial Contacts

1.  A partial contact has only some of its property values fetched from a contact store.  部分属性
2.  All fetched contact objects are partial contacts. 所有读取的联系人都是Partial Contacts
3.  If you try to access a property value that was not fetched, you get an exception. 访问未读取的属性，会抛异常的
4.  If you are unsure which keys were fetched in the contact, it is recommended that you check the availability of the property values before you access them. 因此，建议你访问它们的属性之前先判断是否读取了
5.  You can either use isKeyAvailable: to check the availability of a single contact key, or areKeysAvailable: to check multiple keys.
6.  If the desired keys are not available then refetch the contact with them.
*/

if contact.isKeyAvailable(CNContactPhoneNumbersKey){
    print("\(contact.phoneNumbers)")
}else{
    let keysToFetch = [CNContactGivenNameKey, CNContactFamilyNameKey, CNContactPhoneNumbersKey]
    let refetchedContact = try story.unifiedContactWithIdentifier(contact.identifier, keysToFetch: keysToFetch)
    print("\(contact.phoneNumbers)")
}

//  Unified Contacts 合并联系人

//  保存联系人

























