{{Howto|Intermediate|[[Peter C. Verhage]] <peter@achievo.org>}}

== Preface ==

One of the great strengths of ATK is the small amount of code you need to accomplish various tasks. The last few months there have been some new developments which will make it possible to use even less code. This howto is a quick introduction to the [[atkMetaNode]] which makes it possible to write a node in just a single line of code. Certain parts of this howto require some insight in the way normal atkNode's work, but for the most part no internal ATK knowledge is needed.

== How it works ==

The atkMetaNode uses meta data readily available in the database to determine of which attributes a node should consist of, which type these attributes should have, what their flags should be etc. Most of the time the atkMetaNode is quite able to determine things on it's own, but sometimes you must give some hints to make things work the way you want. After the node construction based on the database meta data is done you can just handle the node as any other ordinary node. This means you can even add your own attributes to the node, like you would normally do, but most of the times this won't be needed.

== Show me the way==

So you would like to know how to use the atkMetaNode in practice? Well here it comes. If our database would contain a table called country which consists of the following columns:

  Name           Type             Extra
  -------------- ---------------- ---------------------------------
  country_id     number           not null, primary key, sequence
  iso_code       varchar(2)       not null, unique
  name           varchar(100)     not null

`
  class Contact extends atkMetaNode
  {
    public static function meta($policy)
    {
      $policy->hasOne("country");
    }
  }
`