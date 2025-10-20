# Assignment Feedback (AI Placement Plugin) #
 
A Moodle AI Placement plugin that provides AI-powered assignment analysis, grading, and content originality checks directly within student-submitted assignment content — accessible through a convenient context menu inside the grading interface.

 ## Features
 
 - Context menu integration within the assignment grading page for selected student text.
 - Three AI-powered analysis options:
   - Feedback: Provides detailed, constructive feedback on the submission.
   - Grade: AAssigns a numeric or letter grade (out of 100) with explanations for strengths and areas of improvement.
   - AI Content Detector: Evaluates the submission for originality and potential AI-generated content.
 - Role-based access control — restricts feature visibility to permitted users (e.g., teachers or managers).
 - Dynamic prompt generation for grading and AI detection based on the selected text or the full submission content.


## Dependencies.

This plugin depends on:

- Moodle AI Provider configuration — ensure an AI provider (e.g., OpenAI, Anthropic, etc.) is set up under Site administration → Plugins → AI → Providers.

- Assignment Activity Submission Type: The plugin works only when the “Online text” submission type is enabled in the assignment settings.

## Installation (Manual) ##

You can install the plugin manually by placing it in the following directory:

    {your/moodle/dirroot}/ai/placement/assignfeedback

Then log in to your Moodle site as an administrator and navigate to:
    Site administration → Notifications
to complete the installation.

Alternatively, you can complete the installation from the command line:

    php admin/cli/upgrade.php

to complete the installation from the command line.

## License ##

© 2025 Raju Thummoji rajutummoji@gmail.com

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License, as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful,
but without any warranty — without even the implied warranty of merchantability or fitness for a particular purpose.
See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program.
If not, see <https://www.gnu.org/licenses/>.
