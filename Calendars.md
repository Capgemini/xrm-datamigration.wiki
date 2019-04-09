Customer service schedule and holiday schedule are stored in Calendar entity. There are four types of calendar in Microsoft Dynamics 365. 


| Calendar| Type | Description|
|:------------- |-------------:|:-----|
| Customer Service Schedule      | 1|
| Holiday Schedule | 2|
| Inner Calendar |-1|Inner calendars are used by other calendars  |
| Default Calendar  |0|


Customer service calendar contain weekly schedules which are stored as inner calendars. So in order to migrate customer service schedule, we have to identify customer service calendar and their inner calendars. Calendar Rule is the entity which holds information about calendar and associated inner calendars. But we cannot directly read Calendar Rule entity.  Below FetchXML query can be used to identify customer service calendar and related inner calendars. 


```xml
<fetch top="50" >
  <entity name="calendar" >
    <attribute name="name" />
    <filter type="or" >
      <condition attribute="type" operator="eq" value="1" />
    </filter>
    <link-entity name="calendarrule" from="calendarid" to="calendarid" alias="CalRule" >
      <attribute name="innercalendarid" />
      <attribute name="calendarid" />
    </link-entity>
  </entity>
</fetch>
```

Once we identified calendar and their inner calendar GUIDs.  We can apply filtering in export configuration file of the Data Migration Tool.


```xml
<filter type="or" >
<condition attribute="type" operator="eq" value="1" />
<condition attribute="calendarid" operator="eq" value="<<Inner Calendar ID 1>>" />
<condition attribute="calendarid" operator="eq" value="<<Inner Calendar ID 2>>" />
</filter>
```


If you also would like to migrate Holiday schedule then we can simply extend above filter to include an additional condition.


```xml
<filter type="or" >
<condition attribute="type" operator="eq" value="1" />
<condition attribute="type" operator="eq" value="2" />
<condition attribute="calendarid" operator="eq" value="<<Inner Calendar ID 1>>" />
<condition attribute="calendarid" operator="eq" value="<<Inner Calendar ID 2>>" />
</filter>
```

Schema used:
```xml
  <entity name="calendar" displayname="Callendar" etc="4201" primaryidfield="calendarid" primarynamefield="CalendarId" disableplugins="false">
    <fields>
      <field displayname="CalendarId" name="calendarid" type="guid" primaryKey="true" />
      <field displayname="HolidayScheduleCalendarid" name="holidayschedulecalendarid" type="entityreference" lookupType="calendar" />
      <field displayname="BusinessUnitId" name="businessunitid" type="entityreference" lookupType="businessunit" />
      <field displayname="Callendar Type" name="type" type="optionsetvalue" />
      <field displayname="Description" name="description" type="string" />
      <field displayname="Name" name="name" type="string" />
      <field displayname="ISShared" name="isshared" type="boolean" />
    </fields>
  </entity>
```

