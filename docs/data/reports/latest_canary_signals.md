# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T09:22:51.299448+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0063` n `13`; crypto_alt avg `0.0115` n `240`; crypto_major avg `-0.0809` n `8`; equity avg `-0.0195` n `170`; fx avg `0.0045` n `6`; index avg `-0.0026` n `27`; metal avg `-0.0011` n `21`; unknown avg `-0.0472` n `1291`
- 1h: commodity avg `-0.0019` n `13`; crypto_alt avg `-0.0991` n `240`; crypto_major avg `0.0453` n `8`; equity avg `-0.0859` n `170`; fx avg `0.0051` n `6`; index avg `-0.009` n `27`; metal avg `0.0003` n `21`; unknown avg `0.2301` n `1275`
- 4h: commodity avg `0.0008` n `13`; crypto_alt avg `0.3381` n `240`; crypto_major avg `0.5481` n `8`; equity avg `-0.061` n `170`; fx avg `0.0142` n `6`; index avg `0.0027` n `27`; metal avg `0.0056` n `21`; unknown avg `-0.2155` n `1196`
- 24h: commodity avg `0.043` n `13`; crypto_alt avg `-1.1425` n `240`; crypto_major avg `-0.7652` n `8`; equity avg `-0.4176` n `170`; fx avg `-0.0008` n `6`; index avg `-0.0278` n `27`; metal avg `-0.0488` n `21`; unknown avg `4.657` n `956`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1186`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0786`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0761`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0664`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0601`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.057`, n `668`, weak_sample_signal
