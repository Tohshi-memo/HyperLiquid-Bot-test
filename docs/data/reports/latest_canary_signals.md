# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T05:07:31.911817+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0367` n `13`; crypto_alt avg `-0.109` n `240`; crypto_major avg `-0.1681` n `8`; equity avg `-0.1124` n `188`; fx avg `-0.0071` n `6`; index avg `-0.0143` n `27`; metal avg `-0.021` n `21`; unknown avg `-0.0469` n `1350`
- 1h: commodity avg `-0.0127` n `13`; crypto_alt avg `0.1725` n `240`; crypto_major avg `0.1326` n `8`; equity avg `0.1643` n `188`; fx avg `-0.018` n `6`; index avg `0.0143` n `27`; metal avg `-0.135` n `21`; unknown avg `1.9186` n `1348`
- 4h: commodity avg `-0.0956` n `13`; crypto_alt avg `-0.5172` n `240`; crypto_major avg `-0.7456` n `8`; equity avg `-0.6885` n `188`; fx avg `-0.0155` n `6`; index avg `-0.0872` n `27`; metal avg `-0.2671` n `21`; unknown avg `5.1064` n `1338`
- 24h: commodity avg `0.5545` n `13`; crypto_alt avg `0.9622` n `240`; crypto_major avg `1.8429` n `8`; equity avg `-1.6914` n `188`; fx avg `-0.0241` n `6`; index avg `-0.0941` n `27`; metal avg `-0.2233` n `21`; unknown avg `2.9574` n `1018`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1224`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1034`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0818`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.078`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.069`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0673`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0671`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0649`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.061`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `-0.0602`, n `668`, weak_sample_signal
