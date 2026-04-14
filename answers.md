Task 1

  Field                   Classification

full_name                    Direct PII
email                        Direct PII
date_of_birth                Idirect PII
zip_code                     Indirect PII
job_title                    Indirect PII
diagnosis_notes              Indirect PII

1.  Drop high risk direct identifiers (full_name and email) that have no research value.
2.  Mask (zip_code, date_of_birth) to prevent re-identification.
3.  Pseudonymize (diagnosis_notes) to remove any senstive personal details.

Task 2

1.  The script makes 100 consecutive API requests, which can overwhelm the provider server.

    Corrected code is:
'''python
    import time
    for page in range(1, 101):
        (response = requests.get(API_URL, params={"page": page, "key": API_KEY})
        # Addinf a delay (e.g., 1 second) to respect server resources
        time.sleep(1) 
        data = response.json()
        records.extend(data["results"]))'''

2. The script extracts data from the API and saves it permanently, which is not ethical.

process_data_temporarily(records)

