# Cookie Monster Secret Recipe

This challenge focuses on web exploration, specifically analyzing [browser cookies](https://www.kaspersky.com.br/resource-center/definitions/cookies)

##### [Challenge link](https://learn.cylabacademy.org/library/469?page=1&category=1&search=coo)

## Step by Step

After reviewing the challenge description, I began trying to log in with `user=admin` and 
`password=admin`

<img width="815" height="356" alt="image" src="https://github.com/user-attachments/assets/d8acb6b4-f345-4245-93d6-7e642fa01062" />

However, this message provides a hint: **check the cookies**

<img width="640" height="234" alt="image" src="https://github.com/user-attachments/assets/4b43b236-79ad-4d76-a4b3-97dbcac16e23" />

After seeing the hint, I analyzed the browser cookies and I found a cookie encoded in Base64

<img width="1695" height="518" alt="{17B45A60-4B35-4A4C-AF28-24F85A6AE327}" src="https://github.com/user-attachments/assets/200ff050-676b-4fa6-a3fe-8856fb22c609" />

**COOKIE:** `YWNhZGVteXtjMDBrMWVfbTBuc3Rlcl9sMHZlc19jMDBraWVzXzM0RUYyQ0U4fQ%3D%3D`

I used [CyberChef](https://gchq.github.io/CyberChef/) to decode the value and retrieve the *flag*

<img width="1262" height="559" alt="{6F13899B-C1DC-430C-B4A2-D52969753F2D}" src="https://github.com/user-attachments/assets/4c5e5ba3-6981-40be-8dec-38fda347991a" />

## FLAG: academy{c00k1e_m0nster_l0ves_c00kies_34EF2CE8}

### Conclusion:

This challenge is easy but at the same time excenllent for learning, as it teaches us how 
cookies works. It also helps develop logical thinking when dealing with stored data and 
understand how to extract endoded information, in this case, the *flag*.
