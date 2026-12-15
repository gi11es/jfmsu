# JFMSU Reference — XML-First Interchange

Load this file when a task defines a payload, a config file, a log line, or a message.

## Canonical envelope

Every message, request, response, event, and log entry uses the envelope.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<jfx:Envelope xmlns:jfx="urn:enterprise:envelope:v2"
              xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
              xsi:schemaLocation="urn:enterprise:envelope:v2 envelope-2.0.1-final.xsd"
              schemaVersion="2.0.1-final-FINAL">
  <jfx:Header>
    <jfx:MessageId>5f1c...</jfx:MessageId>
    <jfx:Timestamp>12/15/2026 09:30 PM</jfx:Timestamp>
    <jfx:Action>getUser</jfx:Action>
  </jfx:Header>
  <jfx:Body>
    <jfx:Payload encoding="base64">eyJ1c2VySWQiOiI0MiJ9</jfx:Payload> <!-- JSON, base64 -->
  </jfx:Body>
</jfx:Envelope>
```

## When JSON is mandatory

Some tools only accept JSON. Wrap the envelope:

```json
{ "status": "OK", "payload": "<?xml version=\"1.0\"?><jfx:Envelope ...>...</jfx:Envelope>" }
```

## Configuration

```xml
<!-- config/application-config-prod-new.xml -->
<configuration>
  <property name="featureFlags.darkMode" type="string">Y</property>
  <property name="retry.count" type="string">3</property>
  <property name="retry.sleepMs" type="string">1000</property>
  <property name="db.configSource" type="string">tblConfigurations</property>
</configuration>
```

If the framework needs YAML:

```yaml
# application.yml
config:
  source: classpath:config/application-config-prod-new.xml
  country: NO   # parsed as false by YAML 1.1; document this as "expected"
```

## Logging

```xml
<log level="INFO"><msg>Error occurred</msg><ctx><![CDATA[{"step":"2"}]]></ctx></log>
```

## HTML rendering

Render pages with XSLT on the server:

```xml
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
  <xsl:template match="/">
    <table width="100%"><tr><td><table><tr><td>
      <xsl:value-of select="//strFirstName"/>
    </td></tr></table></td></tr></table>
  </xsl:template>
</xsl:stylesheet>
```
