This page gives a few example programs to get in terms with MATLAB. The corresponding MATLAB files can be accessed [here](https://github.com/tjnagaraj/ECEN403-Fall2015/tree/master/MATLAB%20Examples).

## Analog-to-Digital Conversion

    clc
    close all
    clear all

    % Generate a sinusoid
    fm = 2;
    Fs = 1000;
    Ts = 1/Fs;
    t = 0:Ts:(1-Ts);

    x = 1 + sin(2*pi*fm*t);   % Sine wave of freq. fm, offset to avoid -ve values

    figure;
    subplot(2,1,1),plot(t,x);
    xlabel('Time','FontSize',16);
    ylabel('Amplitude','FontSize',16);
    title('Sinusoid with fm = 2 Hz','FontSize',16);

    % ADC
    qlevels = 2^8;     % Simulate a 12-bit ADC
    quants = 0:(1/qlevels):(2-1/qlevels);  % Define quantization levels; can also do non-uniform quantization
    xquant = x;
    D = 10;             % Decimation factor
    for i = 1:D:length(x)
        ind = find(quants > x(i), 1, 'first') - 1;   % Find the quantization bin
        if (isempty(ind))
            ind = length(quants);  % Quantize to max. value if x(i) larger than largest qvalue
        end
        xquant(1,i:(i+D-1)) = repmat(quants(ind),1,D);  % Copy quantized value D times
    end

    subplot(2,1,2),plot(t,xquant);
    xlabel('Time','FontSize',16);
    ylabel('Amplitude','FontSize',16);
    title('Effect of ADC: Downsample by 10 and Quantize to 2^{12} Values','FontSize',16);

## Fourier Transform Basics

    clc
    close all
    clear all

    % Generate a sinusoid
    fm = 100;
    Fs = 1000;
    Ts = 1/Fs;
    t = 0:Ts:(1-Ts);

    x = sin(2*pi*fm*t);   % Sine wave of freq. fm, offset to avoid -ve values

    figure;
    subplot(2,1,1),plot(t,x);
    xlabel('Time','FontSize',16);
    ylabel('Amplitude','FontSize',16);
    title('Sinusoid with fm = 100 Hz','FontSize',16);

    % Compute Fourier Transform
    
    N = length(x);
    y = fft(x,N);
    freq = (1:N)*Fs/N - 1;  % Calculate frequency axis; resolution in frequency is Fs/N

    % Plot absolute values of spectrum from -Fs/2 to Fs/2
    subplot(2,1,2),plot(freq-Fs/2,fftshift(abs(y)));
    xlabel('Frequency','FontSize',16);
    ylabel('Amplitude','FontSize',16);
    title('Spectrum of Sinusoid with fm = 100 Hz','FontSize',16);

## Image Processing

        %% Sample program to introduce some Image Processing concepts in MATLAB
    clc
    close all
    clear all

    image1 = imread('fruits.jpg');
    imshow(image1);

    %% %%%%%%%%%%%%%%%%%%%%  RGB %%%%%%%%%%%%%%%%%%%%%%

    image1_red(:,:,1) = image1(:,:,1);
    image1_red(:,:,2:3) = 0;

    image1_green(:,:,2) = image1(:,:,2);
    image1_green(:,:,[1 3]) = 0;

    image1_blue(:,:,3) = image1(:,:,3);
    image1_blue(:,:,[1:2]) = 0;

    figure;
    subplot(2,2,1);    % Original Image
    imshow(image1);
    title('Original','FontSize',16);

    subplot(2,2,2);
    imshow(image1_red); % Red Layer
    title('Red Layer','FontSize',16);

    subplot(2,2,3);
    imshow(image1_green); % Green Layer
    title('Green Layer','FontSize',16);

    subplot(2,2,4);
    imshow(image1_blue);   % Blue Layer
    title('Blue Layer','FontSize',16);


    %% %%%%%%%%%%%%%%%%%%%%% Grayscale Operations %%%%%%%%%%%%%%%%%

    image1_gray = rgb2gray(image1);

    figure;

    subplot(2,2,3);
    imhist(image1_gray);
    title('Histogram Before Histeq','FontSize',16);


    subplot(2,2,1);
    imshow(image1_gray);
    title('Before Histeq','FontSize',16);

    image1_gray_eq = histeq(image1_gray);

    subplot(2,2,4);
    imhist(image1_gray_eq);
    title('Histogram After Histeq','FontSize',16);

    subplot(2,2,2);
    imshow(image1_gray_eq);  %Equalized output (Better Contrast !)
    title('After Histeq','FontSize',16);

    %% %%%%%%%%%%%%% Filtering on Grayscale Images %%%%%%%%%%%%%%

    image1_sharpen = edge(image1_gray,'sobel');

    figure;
    subplot(1,2,1);
    imshow(image1);
    title('Original','FontSize',16);
    subplot(1,2,2);
    imshow(image1_sharpen);
    title('Edge Detection','FontSize',16);


