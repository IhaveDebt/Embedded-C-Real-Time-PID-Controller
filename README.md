#include <stdio.h>
#include <stdint.h>

float setpoint = 100.0;
float kp = 0.8f, ki = 0.3f, kd = 0.1f;

float prev_error = 0;
float integral = 0;

float read_feedback()
{
    static float v = 80;
    v += (v * 0.01f) - 0.3f;
    return v;
}

float pid_step(float feedback)
{
    float error = setpoint - feedback;
    integral += error;
    float derivative = error - prev_error;

    prev_error = error;

    return kp * error + ki * integral + kd * derivative;
}

int main()
{
    for (int i = 0; i < 30; i++)
    {
        float f = read_feedback();
        float out = pid_step(f);
        printf("FB=%0.2f  OUT=%0.2f\n", f, out);
    }
    return 0;
}
