## Introduction

## Why Serialization and Deserialization

## How Do We Achieve This

## Let’s First Understand Serialization

## Let’s have look at Deserialization

### XMLString for DeSerialization

## Usage of XmlDocument.LoadXml

```
using System;
using System.Xml;

public class Sample
{
    public static void Main()
    {
        // Create the XmlDocument.
        XmlDocument doc = new XmlDocument();
        doc.LoadXml("<item><name>wrench</name></item>");

        // Add a price element.
        XmlElement newElem = doc.CreateElement("price");
        newElem.InnerText = "10.95";
        doc.DocumentElement.AppendChild(newElem);

        XmlWriterSettings settings = new XmlWriterSettings();
        settings.Indent = true;
        // Save the document to a file and auto-indent the output.
        XmlWriter writer = XmlWriter.Create("data.xml", settings);
        doc.Save(writer);
    }
}

/*
<?xml version="1.0" encoding="utf-8"?>
<item>
  <name>wrench</name>
  <price>10.95</price>
</item>
*/
```

## References
1. [Serialization and Deserialization in ASP.NET with C#](https://www.codeproject.com/Articles/36781/Serialization-and-Deserialization-in-ASP-NET-with)