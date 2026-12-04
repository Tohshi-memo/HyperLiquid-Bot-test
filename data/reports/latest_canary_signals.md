# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T06:07:25.919866+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `1.9533` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.6638` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0226` n `13`; crypto_alt avg `-0.1705` n `240`; crypto_major avg `-0.2944` n `8`; equity avg `0.4083` n `169`; fx avg `0.0114` n `6`; index avg `0.0371` n `27`; metal avg `0.0386` n `21`; unknown avg `0.2118` n `1231`
- 1h: commodity avg `0.0458` n `13`; crypto_alt avg `-0.3967` n `240`; crypto_major avg `-0.1841` n `8`; equity avg `-0.4692` n `169`; fx avg `0.0008` n `6`; index avg `-0.0661` n `27`; metal avg `-0.2579` n `21`; unknown avg `0.0852` n `1235`
- 4h: commodity avg `-0.2127` n `13`; crypto_alt avg `-1.3753` n `240`; crypto_major avg `-2.1408` n `8`; equity avg `-4.0941` n `169`; fx avg `-0.019` n `6`; index avg `-0.477` n `27`; metal avg `-0.8156` n `21`; unknown avg `7.3882` n `1221`
- 24h: commodity avg `-0.4194` n `13`; crypto_alt avg `-1.5477` n `240`; crypto_major avg `-2.8373` n `8`; equity avg `-1.5751` n `169`; fx avg `-0.0502` n `6`; index avg `-0.302` n `27`; metal avg `-0.6169` n `21`; unknown avg `418.2506` n `1008`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0914`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0872`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0853`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0808`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0781`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0707`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0701`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0619`, n `668`, weak_sample_signal
