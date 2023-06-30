Welcome to the k1-theme-v2 wiki!

# Template Parts Args Documentation 

## content-bg-rolling-hills
![Screenshot 2023-06-29 at 7 54 48 PM](https://github.com/kingdom-one/k1-theme-v2/assets/16909402/cc1382e0-6fb8-4eab-91af-331cf92e3e0d)

All args are escaped in the template-part.

```php
$args = array(
  'id'          => 'string', // for css id; not in ACF
  'class'       => 'the-plan', // for css class; not in ACF
  'headline'    => 'string',
  'subheadline' => 'Our Tools, Training & Talent deliver the expertise you need to develop a healthy ministry. ',
  'cta'         => array(
    'text' => 'Get Started',
    'link' => '/get-started',
  ),
  'row_2'       => 'string', // ACF WYSIWYG area
);