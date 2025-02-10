# Kafka Basics

## Note1: ![Kafka-Notes_pages-to-jpg-0002](https://github.com/user-attachments/assets/3705705c-82c2-4051-98f2-9bacb18bc36d)  
***
## Note2: ![Kafka-Notes_pages-to-jpg-0004](https://github.com/user-attachments/assets/04b44a86-5414-444c-a60a-6f59a38db6ae)  
***
## Note3: ![Kafka-Notes_pages-to-jpg-0005](https://github.com/user-attachments/assets/31254c17-7748-4f24-994a-47abdc856b54)  
***
## Note4: ![Kafka-Notes_pages-to-jpg-0007](https://github.com/user-attachments/assets/b134402d-c862-4d8d-aeb8-bb2a5c8fa9d9)  
***
## Note5: ![Kafka-Notes_pages-to-jpg-0008](https://github.com/user-attachments/assets/d6042271-2f02-463f-92fb-2d079e71a083)  

***

# **PyArrow**

## **What it is:**
PyArrow is a Python library that provides a cross-language development platform for in-memory data. It's part of the Apache Arrow project. It's designed for efficient data processing and transport. Think of it as a way to represent and work with data in a very fast and standardized way, regardless of the programming language.

## **How TurboML uses it:**
- **Data Serialization and Transport:** TurboML uses PyArrow for serializing and transporting data, especially when dealing with streaming data and communication between different components of the system. The documentation mentions its use with the "Arrow Flight Protocol over gRPC" (see gRPC below). This means PyArrow is used to format data into a standard "RecordBatch" format that can be quickly sent and received.
- **Dataset Uploads:** The `OnlineDataset.add_pd()` method internally uses the Arrow Flight Protocol for uploading data. This implies PyArrow is used to convert Pandas DataFrames into Arrow format for efficient upload.
- **gRPC Communication:** PyArrow is used in conjunction with gRPC (explained below) for efficient data transfer. The documentation shows examples of using a `pyarrow.flight.connect` to connect to TurboML's Arrow server. Data is sent as serialized protobuf binary messages within Arrow's format.
- **Schema Handling:** The documentation mentions using `pyarrow.schema` to define the expected data schema (a column named 'value' with serialized protobuf binary messages). This ensures data consistency.
- **Reference:** "Here we have defined a helper function `write_batch` to write pyarrow record batch given a pyarrow flight client instance." in [[Stream Dataset to Deployed Models](https://docs.turboml.com/general_examples/stream_dataset_online/)](https://docs.turboml.com/general_examples/stream_dataset_online/)

# **gRPC**

## **What it is:**
gRPC is a high-performance, open-source Remote Procedure Call (RPC) framework. It allows a client application to directly call methods on a server application on a different machine as if it were a local object. It uses Protocol Buffers (protobuf) as its Interface Definition Language (IDL) and as its underlying message interchange format.

## **How TurboML uses it:**
- **Client-Server Communication:** TurboML uses gRPC for communication between different parts of the system, particularly for data ingestion and interaction with deployed models.
- **Arrow Flight Protocol:** TurboML uses the Arrow Flight protocol *over* gRPC. Arrow Flight is a specific protocol built on top of gRPC that's optimized for high-performance data transfer using the Arrow format.
- **Data Upload:** The documentation shows examples of uploading data to registered datasets using gRPC. This involves creating a `pyarrow.flight.connect` to the TurboML Arrow server and using `do_put` to send data.
- **Custom Model Serving (BYOM):** The "TF-IDF Example" and "ResNet Example" notebooks demonstrate using gRPC to interact with custom models deployed as gRPC servers. TurboML provides a `tb.GRPCClient` class to facilitate this.
- **Reference:** "Here we use the **upload_df** method provided by the **OnlineDataset** class to upload data to a registered dataset. This method internally uploads the data using the **Arrow Flight Protocol** over gRPC." in [[Stream Dataset to Deployed Models](https://docs.turboml.com/general_examples/stream_dataset_online/)](https://docs.turboml.com/general_examples/stream_dataset_online/)

# **In Summary, within TurboML:**

1. **Data is often represented using PyArrow's efficient in-memory format.** This makes data processing and transfer faster.
2. **gRPC provides the communication framework.** It allows different parts of TurboML (and your custom code) to talk to each other, even if they are running on different machines.
3. **Arrow Flight (built on gRPC) is used for high-speed data transfer.** This is especially important for streaming data and large datasets.
4. **Protocol Buffers (protobuf) are used as the data serialization format within gRPC.** This is a language-neutral, platform-neutral, extensible mechanism for serializing structured data.

The combination of these technologies allows TurboML to handle real-time data streams and communicate efficiently between its various components.