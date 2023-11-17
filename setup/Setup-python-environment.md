# Setup python environment

To set up the Python environment for the AST5110 course, follow these steps:

1. **Create a New Environment:**
   Use [Mamba](https://mamba.readthedocs.io/en/latest/) (a faster alternative to Conda) to create a new environment specifically for this course. This helps in managing dependencies and avoiding conflicts with other projects. Run the following commands in your terminal:
   ```bash
   mamba create --name ast5110_course python=3.11
   mamba activate ast5110_course
   ```

2. **Install Required Packages:**
   Once the environment is activated, install the necessary packages. You should have a `requirements.txt` file provided for the course. Install these dependencies using Mamba by running:
   ```bash
   mamba install --file requirements.txt
   ```

3. **Install Course-Specific Files:**
   Navigate to the root directory of the course (`AST5110/`), where you should find `setup.cfg` and `setup.py` files. Install the course-specific library by running:
   ```bash
   pip install -e .
   ```

4. **Import the Course Library:**
   To start using the course library, import it in your Python script or interactive environment:
   ```python
   import nm_lib as nm
   ```

### Additional Dependencies

- **Pytest:** For running tests in Continuous Integration/Continuous Deployment (CI/CD), install [pytest](https://docs.pytest.org/).

- **Pre-commit:** For maintaining code quality, use [pre-commit](https://pre-commit.com). To clean the code according to the defined pre-commit hooks, run:
  ```bash
  pre-commit run -a
  ```

These steps will set up a dedicated Python environment with all the required dependencies for your AST5110 course, ensuring a smooth and conflict-free experience.