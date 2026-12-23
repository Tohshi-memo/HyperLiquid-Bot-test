# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-23T05:22:47.734483+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1534` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0328` n `13`; crypto_alt avg `-0.2149` n `240`; crypto_major avg `-0.2129` n `8`; equity avg `-0.0729` n `188`; fx avg `0.0093` n `6`; index avg `-0.0077` n `27`; metal avg `0.0447` n `21`; unknown avg `2.4567` n `1372`
- 1h: commodity avg `-0.0625` n `13`; crypto_alt avg `-0.2337` n `240`; crypto_major avg `-0.0935` n `8`; equity avg `0.0955` n `188`; fx avg `-0.0044` n `6`; index avg `0.0035` n `27`; metal avg `-0.0544` n `21`; unknown avg `5.0528` n `1348`
- 4h: commodity avg `-0.1212` n `13`; crypto_alt avg `-0.9476` n `240`; crypto_major avg `-1.2457` n `8`; equity avg `-0.8338` n `188`; fx avg `-0.0255` n `6`; index avg `-0.0923` n `27`; metal avg `-0.2253` n `21`; unknown avg `4.6324` n `1334`
- 24h: commodity avg `0.4988` n `13`; crypto_alt avg `1.1345` n `240`; crypto_major avg `2.2268` n `8`; equity avg `-1.6373` n `188`; fx avg `0.0004` n `6`; index avg `-0.0933` n `27`; metal avg `-0.2481` n `21`; unknown avg `5.3161` n `1018`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1255`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1036`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0821`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0798`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0691`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0678`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0613`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0598`, n `668`, weak_sample_signal
