# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-20T09:07:31.008359+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0067` n `13`; crypto_alt avg `-0.0755` n `240`; crypto_major avg `0.0011` n `8`; equity avg `-0.0025` n `170`; fx avg `0.0` n `6`; index avg `0.0012` n `27`; metal avg `0.0001` n `21`; unknown avg `0.4947` n `1273`
- 1h: commodity avg `0.0041` n `13`; crypto_alt avg `-0.1685` n `240`; crypto_major avg `-0.0064` n `8`; equity avg `-0.1021` n `170`; fx avg `0.0008` n `6`; index avg `-0.0026` n `27`; metal avg `-0.0025` n `21`; unknown avg `0.2231` n `1268`
- 4h: commodity avg `0.0108` n `13`; crypto_alt avg `0.0364` n `240`; crypto_major avg `0.3472` n `8`; equity avg `-0.0536` n `170`; fx avg `0.0186` n `6`; index avg `0.0057` n `27`; metal avg `0.0076` n `21`; unknown avg `-0.1184` n `1198`
- 24h: commodity avg `0.0331` n `13`; crypto_alt avg `-1.188` n `240`; crypto_major avg `-0.7682` n `8`; equity avg `-0.4161` n `170`; fx avg `-0.0053` n `6`; index avg `-0.0254` n `27`; metal avg `-0.0515` n `21`; unknown avg `4.8151` n `946`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1187`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0789`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0751`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0665`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0652`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0615`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0594`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0572`, n `668`, weak_sample_signal
