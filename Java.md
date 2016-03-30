### Blocking Executor:
https://today.java.net/pub/a/today/2008/10/23/creating-a-notifying-blocking-thread-pool-executor.html
```java
public class BlockingThreadPoolExecutor extends ThreadPoolExecutor {
	private static final Logger LOG = Logger.getLogger(BlockingThreadPoolExecutor.class);
	private final Semaphore semaphore;

	public BlockingThreadPoolExecutor(int nThreads) {
		super(nThreads, nThreads,
				0L, TimeUnit.MILLISECONDS, new ArrayBlockingQueue<Runnable>(nThreads));
		this.semaphore = new Semaphore(nThreads);
	}

	@Override
	public void execute(Runnable task) {
		try {
			semaphore.acquire();
		} catch (InterruptedException e) {
			LOG.error("interrupted", e);
			throw new RuntimeException(e);
		}

		boolean failed = true;
		try {
			super.execute(task);
			failed = false;
		} finally {
			if (failed) {
				semaphore.release();
			}
		}
	}

	@Override
	protected void afterExecute(Runnable r, Throwable t) {
		semaphore.release();
	}
}
```

```java
final ExecutorService pool = new BlockingThreadPoolExecutor(param.nThreads);
final ExecutorService cPool = Executors.newCachedThreadPool();
try {
	for (final String task : tasks) {
		final Future<Boolean> future = pool.submit(new Task(task));
		cPool.submit(new Runnable() {
			@Override
			public void run() {
				try {
					future.get(10, TimeUnit.MINUTES);
				} catch (TimeoutException e) {
					// trace
					future.cancel(true);
				} catch (Throwable t) {
					// trace
				}
			}
		});
	}
} finally {
	pool.shutdown();
	try {
		if (!pool.awaitTermination(5, TimeUnit.MINUTES)) {
			pool.shutdownNow();
			if (!pool.awaitTermination(1, TimeUnit.MINUTES)) {
				LOG.error("pool did not terminate");
			}
		}
	} catch (InterruptedException e) {
		pool.shutdownNow();
	}
}
```

### Lazy initialization holder class idiom (in Effective Java book)
```java
public class MyLazyComponent {
       // Lazy initialization holder class idiom for static fields
       private static class FieldHolder {
               static final MyLazyComponent field = new MyLazyComponent();
       }

       public static MyLazyComponent getInstance() {
               return FieldHolder.field;
       }

       private MyLazyComponent() {
       }
}
```

### equals & hashCode contract
 - `a'.hashCode() == a.hashCode()` if state modification between a -> a' doesn't impact equals implementation.
 - `a.hashCode() == b.hashCode` if `a.equals(b)`
 - `a.hashCode()` may be `== b.hashCode()` even if not `a.equals(b)`

### Classpath
```sh
LIB=/path/to/lib
java -cp "$LIB/*" ...
```

### SimpleDateFormat
```java
SimpleDateFormat sdf = new SimpleDateFormat("dd/MM/yy");
// Pour palier le fait que les années ne sont que sur deux caractères:
Calendar cal = Calendar.getInstance();
cal.clear();
cal.set(Calendar.YEAR, 2000);
sdf.set2DigitYearStart(cal.getTime());
```

### URL to Path
```java
URL url = Resources.getResource(...);
try {
  return new File(url.toURI());
} catch (URISyntaxException e) {
...
}
```
```java
final Properties params = new Properties();
InputStream in = null;
try {
  final URL url = Resources.getResource("scenarisk/hbase.properties");
  in = Resources.asByteSource(url).openStream();
  params.load(in);
} finally {
...
}
```

### JAXB
```java
    public static Unmarshaller createUnmarshaller(ReferentielEco ref, int dateCalcul) throws JAXBException {
        final JAXBContext jc = JAXBContext.newInstance(ValeurXML.class);
        final Unmarshaller um = jc.createUnmarshaller();
        um.setEventHandler(new DefaultValidationEventHandler()); // pour remonter les exceptions lancées par les XMLAdapter
        um.setListener(new Unmarshaller.Listener() {
            @Override
            public void afterUnmarshal(Object target, Object parent) {
                if (target instanceof AfterUnmarshall) {
                    ((AfterUnmarshall) target).afterUnmarshal(ref, dateCalcul);
                }
            }
        });
        return um;
    }
```

#### XSD

##### Generation
```java
        final JAXBContext jc = JAXBContext.newInstance(ValeurXML.class, ListeValeurXML.class);
        jc.generateSchema(new SchemaOutputResolver() {
            @Override
            public Result createOutput(String namespaceUri, String suggestedFileName) throws IOException {
                return new StreamResult(new File(baseDir,/*suggestedFileName*/"ValeurXML.xsd"));
            }
        });
```

##### Validation
```java
        final URL xsd = Resources.getResource("ValeurXML.xsd");
        SchemaFactory sf = SchemaFactory.newInstance(XMLConstants.W3C_XML_SCHEMA_NS_URI);
        Schema schema = sf.newSchema(xsd);
        Validator validator = schema.newValidator();
        
        Source xml;
        try {
            validator.validate(xml);
        } catch (SAXException e) {
            if (e instanceof SAXParseException) {
                System.out.println("line = " + ((SAXParseException) e).getLineNumber());
                System.out.println("column = " + ((SAXParseException) e).getColumnNumber());
            }
            System.out.println("Reason: " + e.getMessage());
       }
```
### Mix StAX and JAXB
```java
final Unmarshaller um = ValeurXML.createUnmarshaller(referentielEco, 0);
final XMLInputFactory xmlInputFactory = XMLInputFactory.newInstance();


XMLStreamReader xmlsr = null;
InputStream is = null;
try {
    // final String contentType = Files.probeContentType(f.toPath()); // does not work for gzipped xml file
    final MediaType contentType = contentType(f); // tika
    if (MediaType.APPLICATION_XML.equals(contentType)) {
        xmlsr = xmlInputFactory.createXMLStreamReader(new StreamSource(f));
    } else if (GZIP.equals(contentType)) {
        is = Files.asByteSource(f).openBufferedStream();
        is = new GZIPInputStream(is);
        xmlsr = xmlInputFactory.createXMLStreamReader(new StreamSource(is, f.getPath()));
    }
    while (xmlsr.hasNext()) {
        xmlsr.next();
        if (xmlsr.isStartElement() && "ValeurXML".equals(xmlsr.getLocalName())) {
            final ValeurXML o = um.unmarshal(xmlsr, ValeurXML.class).getValue();
            if (footprintMeasured) {
                final Footprint footprint = ObjectGraphMeasurer.measure(o);
                min = min(min, footprint);
                max = max(max, footprint);
            }
        }
    }
} finally {
    IOUtils.closeQuietly(is);
    if (xmlsr != null) {
        try {
            xmlsr.close();
        } catch (XMLStreamException e) {
            logger.error("Erreur lors du chargement de '{}'", f, e);
        }
    }
}
```

### Force XML implementation
```
-Djavax.xml.transform.TransformerFactory=org.apache.xalan.processor.TransformerFactoryImpl
-Djavax.xml.parsers.SAXParserFactory=org.apache.xerces.jaxp.SAXParserFactoryImpl
-Djavax.xml.parsers.DocumentBuilderFactory=org.apache.xerces.jaxp.DocumentBuilderFactoryImpl
```