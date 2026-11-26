##Proof of Loading

(.venv) PS C:\Users\night\Documents\IDS-Project> python scripts/check_data.py --save
attack        packets      paper  feat  malicious
C:\Users\night\Documents\IDS-Project\src\data.py:66: DtypeWarning: Columns (1: 1) have mixed types. Specify dtype option on import or set low_memory=False.
  y = pd.read_csv(_find(attack_dir, "_labels.csv"), header=None, nrows=limit)
ARP_MitM    2,504,267    2504267   115     45.73%
Mirai         764,137     764137   115     84.08%
SYN_DoS     2,771,276    2771276   115      0.25%
Saved results\check_data.txt
(.venv) PS C:\Users\night\Documents\IDS-Project>