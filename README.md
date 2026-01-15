# AWS Bedrock - Multi-Model AI Application

A comprehensive demonstration of AWS Bedrock's capabilities, featuring multiple foundation models including Claude (AI21), Llama 2, and Stable Diffusion. This project includes a Streamlit-based RAG (Retrieval-Augmented Generation) chatbot for PDF documents and standalone scripts for text generation and image synthesis.

## Overview

This project showcases the integration of various AWS Bedrock foundation models for different AI tasks:
- **Document Q&A**: RAG-based chatbot using PDF documents with vector embeddings
- **Text Generation**: Creative text generation using Claude (AI21) and Llama 2 models
- **Image Generation**: AI-powered image creation using Stable Diffusion XL

## Features

- **Multi-Model Support**: Access multiple foundation models through AWS Bedrock
- **RAG Implementation**: Vector-based document retrieval with FAISS
- **PDF Processing**: Load and process PDF documents for Q&A
- **Titan Embeddings**: Amazon Titan for high-quality text embeddings
- **Interactive UI**: Streamlit web interface for easy interaction
- **Text Generation**: Poetry and creative writing with Claude and Llama 2
- **Image Synthesis**: Generate HD images from text prompts

## Project Structure

```
AWS-Bedrock-main/
├── app.py                    # Main Streamlit RAG chatbot application
├── claude.py                 # Claude (AI21) text generation demo
├── llama2.py                 # Llama 2 text generation demo
├── stablediffusion.py        # Stable Diffusion image generation
├── requirements.txt          # Python dependencies
├── test.json                 # Test data/configuration
├── LICENSE                   # License information
├── README.md                 # This file
│
├── data/                     # PDF documents directory (create this)
├── faiss_index/              # Vector store (generated)
└── output/                   # Generated images (auto-created)
    └── generated-img.png
```

## Requirements

- Python 3.8+
- AWS Account with Bedrock access
- AWS CLI configured with credentials
- Access to AWS Bedrock foundation models

### AWS Bedrock Models Used

- **amazon.titan-embed-text-v1**: Text embeddings
- **ai21.j2-mid-v1**: Claude text generation
- **meta.llama2-70b-chat-v1**: Llama 2 chat model
- **stability.stable-diffusion-xl-v0**: Image generation

### Python Dependencies

- boto3 (AWS SDK)
- awscli (AWS CLI)
- streamlit (Web UI)
- langchain & langchain-community (LLM framework)
- FAISS (Vector store)
- PyPDF (PDF processing)
- numpy (Numerical operations)

## Installation

1. Clone or download this repository

2. Navigate to the project directory:
```bash
cd AWS-Bedrock-main
```

3. Create a virtual environment:
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

4. Install dependencies:
```bash
pip install -r requirements.txt
```

5. Install additional required packages:
```bash
pip install streamlit langchain langchain-community faiss-cpu pypdf numpy
```

## AWS Configuration

### 1. Configure AWS Credentials

Set up your AWS credentials using one of these methods:

**Option A: AWS CLI Configuration**
```bash
aws configure
```

Enter your:
- AWS Access Key ID
- AWS Secret Access Key
- Default region (e.g., us-east-1)
- Default output format (json)

**Option B: Environment Variables**
```bash
export AWS_ACCESS_KEY_ID=your_access_key
export AWS_SECRET_ACCESS_KEY=your_secret_key
export AWS_DEFAULT_REGION=us-east-1
```

**Option C: IAM Role** (For EC2 instances)
- Attach an IAM role with Bedrock permissions to your EC2 instance

### 2. Enable Bedrock Model Access

1. Go to AWS Console → Amazon Bedrock
2. Navigate to "Model access"
3. Request access for the following models:
   - Amazon Titan Embeddings G1 - Text
   - AI21 Labs Jurassic-2 Mid
   - Meta Llama 2 70B Chat
   - Stability AI Stable Diffusion XL

### 3. Required IAM Permissions

Ensure your IAM user/role has these permissions:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "bedrock:InvokeModel",
                "bedrock:InvokeModelWithResponseStream"
            ],
            "Resource": "*"
        }
    ]
}
```

## Usage

### 1. RAG Chatbot with PDF Documents

#### Setup
Create a `data` directory and add your PDF files:
```bash
mkdir data
# Copy your PDF files to the data directory
```

#### Run the Application
```bash
streamlit run app.py
```

#### Using the Chatbot

1. **Update Vector Store**: Click "Vectors Update" in the sidebar to process PDFs
2. **Ask Questions**: Enter your question in the text input field
3. **Choose Model**: 
   - Click "Claude Output" for AI21 Jurassic-2 responses
   - Click "Llama2 Output" for Meta Llama 2 responses

The chatbot will:
- Search the vector database for relevant document chunks
- Use the selected LLM to generate detailed answers (250+ words)
- Provide context-aware responses based on your PDFs

### 2. Text Generation Scripts

#### Claude (AI21) Demo
```bash
python claude.py
```
Generates creative text (poetry) using the AI21 Jurassic-2 Mid model.

**Customize the prompt** in `claude.py`:
```python
prompt_data = """
Your custom prompt here
"""
```

#### Llama 2 Demo
```bash
python llama2.py
```
Generates text using Meta's Llama 2 70B Chat model.

**Customize the prompt** in `llama2.py`:
```python
prompt_data = """
Your custom prompt here
"""
```

### 3. Image Generation

#### Stable Diffusion
```bash
python stablediffusion.py
```

Generates images based on text prompts. The image will be saved to `output/generated-img.png`.

**Customize the image prompt** in `stablediffusion.py`:
```python
prompt_data = """
Your image description here
"""
```

**Parameters**:
- `cfg_scale`: Guidance scale (10 = more faithful to prompt)
- `steps`: Number of diffusion steps (50 = higher quality)
- `width` / `height`: Image dimensions (512x512)
- `seed`: Random seed for reproducibility

## Features Deep Dive

### RAG (Retrieval-Augmented Generation)

The chatbot uses a sophisticated RAG pipeline:

1. **Document Loading**: PyPDFDirectoryLoader reads all PDFs from `data/`
2. **Text Splitting**: RecursiveCharacterTextSplitter creates 10,000-character chunks
3. **Embedding**: Amazon Titan converts text to vector embeddings
4. **Vector Store**: FAISS stores embeddings for similarity search
5. **Retrieval**: Finds top 3 most relevant chunks for each query
6. **Generation**: LLM generates answer using retrieved context

### Model Parameters

**AI21 Jurassic-2 Mid**:
- `maxTokens`: 512 (response length)
- `temperature`: 0.8 (creativity)
- `topP`: 0.8 (nucleus sampling)

**Meta Llama 2 70B**:
- `max_gen_len`: 512 (response length)
- `temperature`: 0.5 (lower = more deterministic)
- `top_p`: 0.9 (nucleus sampling)

**Stable Diffusion XL**:
- `cfg_scale`: 10 (prompt adherence)
- `steps`: 50 (quality iterations)
- `seed`: 0 (reproducibility)

## Project Workflow

### PDF Q&A Flow
```
PDF Files → Load → Split → Embed → FAISS Index
                                        ↓
User Question → Embed → Similarity Search → Top K Chunks
                                        ↓
                            Chunks + Question → LLM → Answer
```

### Text Generation Flow
```
Prompt → Format → Bedrock API → Model Processing → Response
```

### Image Generation Flow
```
Text Prompt → Bedrock API → Stable Diffusion → Base64 Image → PNG File
```

## Troubleshooting

### AWS Authentication Issues
```
Error: Could not connect to the endpoint URL
```
**Solution**: 
- Verify AWS credentials are configured correctly
- Check region matches Bedrock availability (use us-east-1 or us-west-2)
- Ensure IAM permissions are granted

### Model Access Issues
```
Error: Model not found or access denied
```
**Solution**:
- Request model access in AWS Bedrock console
- Wait for approval (can take a few minutes)
- Verify model IDs match available models in your region

### FAISS Index Missing
```
Error: Cannot load FAISS index
```
**Solution**:
- Click "Vectors Update" button in the Streamlit sidebar
- Ensure PDFs are in the `data/` directory
- Check write permissions for `faiss_index/` directory

### Import Errors
```
ModuleNotFoundError: No module named 'langchain'
```
**Solution**:
```bash
pip install langchain langchain-community faiss-cpu pypdf
```

## Cost Considerations

AWS Bedrock charges based on usage:
- **Text Generation**: Per 1,000 input/output tokens
- **Embeddings**: Per 1,000 input tokens
- **Image Generation**: Per image generated

Estimated costs (as of 2026):
- Text queries: $0.001 - $0.01 per query
- Image generation: $0.02 - $0.05 per image

**Cost Optimization Tips**:
- Adjust `chunk_size` to reduce embeddings
- Lower `maxTokens` for shorter responses
- Cache vector store instead of rebuilding

## Example Use Cases

### 1. Document Analysis
- Legal document Q&A
- Research paper summarization
- Technical manual assistance

### 2. Content Generation
- Creative writing assistance
- Marketing copy generation
- Code documentation

### 3. Image Creation
- Concept art visualization
- Product mockups
- Social media content

## Advanced Customization

### Custom Prompt Template

Edit the prompt template in `app.py`:
```python
prompt_template = """
Human: Your custom instructions here
<context>
{context}
</context>

Question: {question}# # #   A d j u s t   M o d e l   P a r a m e t e r s 
 
 


Assistant:
```

### Adjust Model Parameters

Tune parameters in each script for different outputs:
- Increase `temperature` for more creative/random responses
- Increase `maxTokens`/`max_gen_len` for longer outputs
- Adjust `cfg_scale` and `steps` for image quality

### Different Models

Change the `model_id` in scripts to use different Bedrock models. Check AWS documentation for available models in your region.

## Security Best Practices

1. **Never commit AWS credentials** to version control
2. **Use IAM roles** when running on EC2/ECS
3. **Apply least privilege** IAM permissions
4. **Enable CloudTrail** for audit logging
5. **Monitor costs** with AWS Budgets

## Performance Tips

- **Batch Processing**: Process multiple queries together when possible
- **Caching**: Save vector store to avoid rebuilding
- **Async Calls**: Use async Bedrock APIs for concurrent requests
- **Chunking Strategy**: Experiment with chunk_size for optimal retrieval

## Limitations

- **Context Window**: LLMs have token limits (512 in current config)
- **Model Availability**: Some models may not be available in all regions
- **Rate Limits**: AWS Bedrock has service quotas and rate limits
- **Cost**: Pay-per-use pricing can add up with heavy usage

## Future Enhancements

- Add conversation memory for multi-turn dialogue
- Implement streaming responses for real-time output
- Support multiple file formats (Word, Excel, etc.)
- Add authentication and user management
- Deploy as serverless application (Lambda + API Gateway)
- Implement model comparison features
- Add prompt engineering templates

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

See LICENSE file for details.

## Resources

- [AWS Bedrock Documentation](https://docs.aws.amazon.com/bedrock/)
- [LangChain Documentation](https://python.langchain.com/)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [FAISS Documentation](https://github.com/facebookresearch/faiss)

## Acknowledgments

- AWS Bedrock for providing foundation model access
- LangChain for the RAG framework
- Streamlit for the interactive UI
- FAISS for efficient vector search

## Support

For issues and questions:
- Check AWS Bedrock documentation
- Review troubleshooting section
- Open an issue in the repository

---

**Note**: This project is for educational and demonstration purposes. Ensure you comply with AWS terms of service and applicable AI usage policies when deploying to production.