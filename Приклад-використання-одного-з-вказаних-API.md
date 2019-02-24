**CODE**

def SearchHotelsByCity(self, city_id):
        '''
        Get a list of hotels available in a city alongwith
        information of each hotel.
        '''
        GO = goibiboAPI('08ef2b85', 'a9bf1194bad1f36b6a5f286d549ad335')
        return (requests.get(self.BASE + "voyager/" +
                "?method=hotels.get_hotels_data_by_city" +
                "&city_id=%d" % city_id, params=self.auth).json())

print(GO.SearchHotelsByCity(6771549831164675055))

**PART OF OUTPUT**

'hotelName': 'Hotel Tiara',
'id': '5c5c68d741a03f20045e4e18',
'images': [
  {
    'status': 'approved',
    'liked': None,
    'thumbUrl': 'https://ugc-content.s3.ap-south-1.amazonaws.com/Bangalore-Hotel%20Tiara-Ramesh-1549644425768.jpg',
    'url': 'https://ugc-content.s3.ap-south-1.amazonaws.com/Bangalore-Hotel%20Tiara-Ramesh-1549644425768.jpg',
    'hotelReviewId': '5c5c68d741a03f20045e4e18',
    'bigUrl': 'https://ugc-content.s3.ap-south-1.amazonaws.com/Bangalore-Hotel%20Tiara-Ramesh-1549644425768.jpg',
    'id': '5c5db2888b99493c00de643f'
  }
],
'fromBooking': True,
'featured': False,
'hotelCity': 'Bangalore',
'voyagerId': '2346387236300030862',
'reviewedDays': 17,
'reviewer': {
  'lastName': 'Kadam',
  'id': '5c5c68d72469032100045b75',
  'firstName': 'Ramesh'
},
'totalRating': 3,
'approvedImageCount': 1,
'reviewTitle': '',
'createdAt': '2019-02-07 17:20:23.175000',
'reviewContent': 'Nice avarage quality with low price.'
}


