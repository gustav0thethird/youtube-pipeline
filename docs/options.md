# Command Line Options

This document provides a comprehensive list of command line options available for customizing the behavior of the YouTube pipeline.

## General Options

- `--help`  
  Displays help information about the command line options available.

- `--version`  
  Shows the current version of the YouTube pipeline.

## Input Options

- `--input <path>`  
  Specifies the path to the input video file or directory containing video files.

- `--config <path>`  
  Allows the user to specify a custom configuration file. The default is `config.json`.

## Output Options

- `--output <path>`  
  Defines the output directory for processed videos. If not specified, the default output location will be used.

- `--format <format>`  
  Sets the output video format. Supported formats include `mp4`, `avi`, and `mov`.

## Processing Options

- `--resolution <width>x<height>`  
  Adjusts the resolution of the output video. For example, `--resolution 1920x1080`.

- `--framerate <fps>`  
  Sets the frame rate for the output video. Common values are `24`, `30`, and `60`.

- `--bitrate <kbps>`  
  Specifies the target bitrate for the output video in kilobits per second.

## Audio Options

- `--audio <path>`  
  Allows the user to specify an audio file to be included in the video.

- `--audio-bitrate <kbps>`  
  Sets the audio bitrate for the output video.

## Advanced Options

- `--dry-run`  
  Runs the pipeline without making any changes, allowing users to preview what would happen.

- `--verbose`  
  Enables verbose logging for debugging purposes.

- `--quiet`  
  Suppresses all output except for errors.

## Help and Documentation

- `--docs`  
  Opens the documentation for the YouTube pipeline in the default web browser.

This list includes the primary command line options available for the YouTube pipeline. For further details, refer to the README or other documentation files in the repository.
