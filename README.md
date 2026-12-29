--Table creation--
<table>
    <tr>
        <th>S.No</th>
        <th>Name</th>
        <th>Roll No</th>
    </tr>
    <tr>
        <td>1</td>
        <td>Sasi</td>
        <td>501</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Sai</td>
        <td>502</td>
    </tr>
</table>

--Table Using colspan Attributes--
<table border="1" cellpadding="10">
    <tr>
        <th colspan="3">Student Details</th>
    </tr>
    <tr>
        <th>S.No</th>
        <th>Name</th>
        <th>Roll No</th>
    </tr>
    <tr>
        <td>1</td>
        <td>Sasi</td>
        <td>501</td>
    </tr>
    <tr>
        <td>2</td>
        <td>Sai</td>
        <td>502</td>
    </tr>
</table>

-- Table using rowspan Attribute --
<table border="1" cellpadding="10">
    <tr>
        <th>Department</th>
        <th>Student name</th>
        <th>Roll No</th>
    </tr>
    <tr>
        <td rowspan="2">CSE</td>
        <td>Arun</td>
        <td>88</td>
    </tr>
    <tr>
        <td>Divya</td>
        <td>92</td>
    </tr>
</table>

--Table using Both rowspan and colspan--
<table border="1" cellpadding="10">
    <tr>
        <th colspan="4">Student Examination Report</th>
    </tr>
    <tr>
        <th rowspan="2">Roll No</th>
        <th rowspan="2">Name</th>
        <th colspan="2">Marks</th>
    </tr>
    <tr>
        <th>Internal</th>
        <th>External</th>
    </tr>
    <tr>
        <td>101</td>
        <td>Ravi</td>
        <td>25</td>
        <td>60</td>
    </tr>
    <tr>
        <td>102</td>
        <td>Priya</td>
        <td>25</td>
        <td>68</td>
    </tr>
</table>