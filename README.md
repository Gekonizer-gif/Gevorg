<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE timeTable [
<!ELEMENT timeTable (complexes, lessons)>
<!ELEMENT complexes (complex+)>
<!ELEMENT lessons (lesson+)>
<!ELEMENT complex (name, address)>
<!ELEMENT lesson (date, time)>
<!ELEMENT name (#PCDATA)>
<!ELEMENT address (#PCDATA)>
<!ELEMENT date (#PCDATA)>
<!ELEMENT time (#PCDATA)>
<!ATTLIST complex code ID #REQUIRED>
<!ATTLIST lesson no CDATA #REQUIRED>
<!ATTLIST lesson complex IDREF #REQUIRED>
]>

<timeTable>
  <complexes>
    <complex code="SPT001">
      <name>Спортивный комплекс "Олимп"</name>
      <address>ул. Спортивная, д. 15</address>
    </complex>
    <complex code="EDU002">
      <name>Учебный центр "Знание"</name>
      <address>пр. Просвещения, д. 42</address>
    </complex>
    <complex code="ART003">
      <name>Арт-пространство "Креатив"</name>
      <address>ул. Творческая, д. 7</address>
    </complex>
  </complexes>
  
  <lessons>
    <lesson no="1" complex="SPT001">
      <date>2024-01-15</date>
      <time>10:00-11:30</time>
    </lesson>
    <lesson no="2" complex="EDU002">
      <date>2024-01-15</date>
      <time>14:00-15:30</time>
    </lesson>
    <lesson no="3" complex="ART003">
      <date>2024-01-16</date>
      <time>16:00-17:30</time>
    </lesson>
    <lesson no="4" complex="SPT001">
      <date>2024-01-16</date>
      <time>18:00-19:30</time>
    </lesson>
  </lessons>
</timeTable>
