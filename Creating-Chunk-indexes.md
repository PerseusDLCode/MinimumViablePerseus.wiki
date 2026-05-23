Use the ChunkIndexer:

```python
from pathlib import Path
from mvp.indexers import ChunkIndexer
from mvp.models import ChunkIndex, ChunkOccurrence

root = Path(to_your_repo)
datadir = root / Path("canonicalLit/canonical-greekLit/data/tlg0003/tlg001")
datafile = datadir / "tlg0003.tlg001.perseus-grc2.xml"

indexer:ChunkIndexer = ChunkIndexer(datafile)
index:ChunkIndex = indexer.generate_chunks()

entry:ChunkOccurrence = index.entries[0]
```
A ChunkOccurrence has two properties: an `xpath` and a `chunk`:

```python
>>> entry.xpath
'/tei:TEI[1]/tei:text[1]/tei:body[1]/tei:div[1]/tei:div[1]/tei:div[1]/tei:p[1]'

>> entry.chunk
'Θουκυδίδης Ἀθηναῖος ξυνέγραψε τὸν πόλεμον τῶν\n              Πελοποννησίων καὶ Ἀθηναίων, ὡς ἐπολέμησαν πρὸς ἀλλήλους, ἀρξάμενος εὐθὺς καθισταμένου\n              καὶ ἐλπίσας μέγαν τε ἔσεσθαι καὶ ἀξιολογώτατον τῶν προγεγενημένων, τεκμαιρόμενος ὅτι\n              ἀκμάζοντές τε ᾖσαν ἐς αὐτὸν ἀμφότεροι παρασκευῇ τῇ πάσῃ καὶ τὸ ἄλλο Ἑλληνικὸν ὁρῶν\n              ξυνιστάμενον πρὸς ἑκατέρους, τὸ μὲν εὐθύς, τὸ δὲ καὶ διανοούμενον.'
```

``