`class Contact extends atkMetaNode
  {
    public [static](http://www.php.net/static) function meta($policy)
    {
      $policy->hasOne("country", "[name] ([iso_code])");
    }
  }`